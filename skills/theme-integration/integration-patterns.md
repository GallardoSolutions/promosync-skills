# PromoSync Integration Patterns

Battle-tested Liquid and JS snippets for reading PromoSync metafields in theme code. Use these when the theme-provided app blocks don't fit (custom UI, cart-level logic, JSON endpoints, etc.).

Typical theme files where these patterns land:
- `sections/main-cart-items.liquid`, cart line pricing + volume popover
- `snippets/cart-drawer.liquid`, drawer pricing + volume popover
- `sections/main-cart-footer.liquid`, adjusted cart total
- `sections/main-product.liquid`, product-page volume pricing display

---

## Volume pricing (`psrestful.part_price_array`)

### Match a tier for a given quantity

```liquid
{%- liquid
  assign ps_price_breaks = variant.metafields.psrestful.part_price_array.value
  assign matched_tier_price = nil

  if ps_price_breaks.size > 0
    for tier in ps_price_breaks
      if target_quantity >= tier.quantityMin
        assign matched_tier_price = tier.price
      endif
    endfor
  endif
-%}
```

Rules:
- `price` is in **integer cents in the store's currency**. Render with `{{ matched_tier_price | money }}`; never divide by 100 and never write a literal currency symbol in front of `money_without_currency`.
- Tiers are ascending; the **last** match wins.
- `ps_price_breaks` is a Liquid array of objects (`.value` unwraps the JSON metafield).
- `target_quantity` must follow the store's volume pricing mode (next section).

### Match the store's volume pricing mode

PromoSync's Quantity Price Breaks Function follows the **Volume Pricing Mode** setting (PromoSync > Settings > Shop Settings, Feature Flags card):

| Mode | Tier quantity at checkout, for each cart line |
|---|---|
| **Per Variant** (default) | The largest quantity among the cart lines of the same variant. Lines of one variant are **not** added together: two lines of 6 are each matched on 6, not 12 |
| **Per Product** | The sum of every cart line of the same product (all sizes and colors, every line counted) |

Usually a variant sits on one cart line, and Per Variant is simply that line's quantity. It differs when the same variant is on several lines, which happens when their line item properties differ. The case that matters for PromoSync: **two decorated products whose charge lines share a run-charge or rush variant.** Each charge line carries its own `_promosync_parent`, so Shopify keeps them apart. With a 50-unit tee and a 200-unit tee sharing one run-charge variant, Per Variant prices **both** run-charge lines at the 200 tier, and Per Product prices both at the 250 tier (and adds any other variant of that charge product in the cart).

Buyers in promotional apparel expect sizes of one style to count together (48 shirts split S/M/L/XL reach the 48+ break), which is what Per Product gives them. Whatever the merchant picks, the theme must compute the same quantity, or the cart shows one price and checkout charges another. There is no shop metafield for the mode, so add a theme setting the merchant sets once to match PromoSync (`config/settings_schema.json`):

```json
{
  "name": "PromoSync",
  "settings": [
    {
      "type": "select",
      "id": "promosync_volume_mode",
      "label": "Volume pricing mode",
      "info": "Match PromoSync > Settings > Shop Settings > Volume Pricing Mode.",
      "options": [
        { "value": "variant", "label": "Per Variant" },
        { "value": "product", "label": "Per Product" }
      ],
      "default": "variant"
    }
  ]
}
```

Then compute the tier quantity for a cart line like this, and use `tier_qty` wherever a snippet matches a tier. It does what the Function does in both modes:

```liquid
{%- liquid
  assign tier_qty = 0
  for line in cart.items
    if settings.promosync_volume_mode == 'product'
      if line.product.id == item.product.id
        assign tier_qty = tier_qty | plus: line.quantity
      endif
    elsif line.variant_id == item.variant_id and line.quantity > tier_qty
      assign tier_qty = line.quantity
    endif
  endfor
-%}
```

On the product page in Per Product mode, the quantity that decides the tier is the input value plus what the cart already holds for the same product. The `cart` object is available in product templates, so the same loop works there with `product.id`, and the JS further down adds the cart sum before matching a tier.

Both modes apply to decoration charge lines too: Per Product sums the lines of a canonical charge product, and Per Variant gives every line of a charge variant the tier of the largest one. Keep run-charge and rush lines at the product quantity (see "Multi-line cart-add"), so either rule works on product quantities.

### Cart line: show discounted unit price when tier matched

```liquid
{%- liquid
  assign tier_qty = 0
  for line in cart.items
    if settings.promosync_volume_mode == 'product'
      if line.product.id == item.product.id
        assign tier_qty = tier_qty | plus: line.quantity
      endif
    elsif line.variant_id == item.variant_id and line.quantity > tier_qty
      assign tier_qty = line.quantity
    endif
  endfor

  assign ps_breaks = item.variant.metafields.psrestful.part_price_array.value
  assign matched_tier_price = nil
  if ps_breaks.size > 0
    for tier in ps_breaks
      if tier_qty >= tier.quantityMin
        assign matched_tier_price = tier.price
      endif
    endfor
  endif

  assign has_tier_discount = false
  if matched_tier_price and matched_tier_price < item.original_price
    assign has_tier_discount = true
  endif
-%}

{%- if has_tier_discount -%}
  <div class="cart-item__discounted-prices">
    <s class="cart-item__old-price product-option">{{ item.original_price | money }}</s>
    <strong class="cart-item__final-price product-option">
      {{ matched_tier_price | money }}
    </strong>
  </div>
{%- else -%}
  <span class="price">{{ item.original_price | money }}</span>
{%- endif -%}
```

### Volume pricing popover (falls back to PromoSync when Shopify native is empty)

```liquid
{%- liquid
  assign has_vol_pricing = false
  if item.variant.quantity_price_breaks.size > 0
    assign has_vol_pricing = true
  endif

  assign psrestful_price_breaks = item.variant.metafields.psrestful.part_price_array.value
  if psrestful_price_breaks.size > 0 and has_vol_pricing == false
    assign has_vol_pricing = true
  endif
-%}

{%- if has_vol_pricing -%}
  {%- if item.variant.quantity_price_breaks.size > 0 -%}
    {%- comment -%} Shopify native breaks {%- endcomment -%}
  {%- elsif psrestful_price_breaks.size > 0 -%}
    <volume-pricing class="parent-display">
      <ul class="list-unstyled">
        {%- for tier in psrestful_price_breaks -%}
          <li>
            <span>{{ tier.quantityMin }}<span aria-hidden="true">+</span></span>
            <span>{{ tier.price | money }}/ea</span>
          </li>
        {%- endfor -%}
      </ul>
    </volume-pricing>
  {%- endif -%}
{%- endif -%}
```

### Adjusted cart total (visual; real discount applied at checkout)

Use this in `main-cart-footer.liquid`. The Shopify Function applies the actual discount at checkout; this just shows the tier-adjusted total in the cart.

```liquid
{%- liquid
  assign adjusted_total = 0
  for item in cart.items
    assign tier_qty = 0
    for line in cart.items
      if settings.promosync_volume_mode == 'product'
        if line.product.id == item.product.id
          assign tier_qty = tier_qty | plus: line.quantity
        endif
      elsif line.variant_id == item.variant_id and line.quantity > tier_qty
        assign tier_qty = line.quantity
      endif
    endfor

    assign ps_breaks = item.variant.metafields.psrestful.part_price_array.value
    assign tier_match = nil

    if ps_breaks.size > 0
      for tier in ps_breaks
        if tier_qty >= tier.quantityMin
          assign tier_match = tier.price
        endif
      endfor
    endif

    if tier_match and tier_match < item.original_price
      assign item_total = tier_match | times: item.quantity
    else
      assign item_total = item.final_line_price
    endif

    assign adjusted_total = adjusted_total | plus: item_total
  endfor
-%}

<div class="totals">
  <h2 class="totals__total">{{ 'sections.cart.estimated_total' | t }}</h2>
  {%- if adjusted_total != cart.total_price -%}
    <p class="totals__total-value">{{ adjusted_total | money_with_currency }}</p>
  {%- else -%}
    <p class="totals__total-value">{{ cart.total_price | money_with_currency }}</p>
  {%- endif -%}
</div>
```

### Product page: pass all variants' tiers to JS for dynamic switching

```liquid
{% assign variant_price_breaks = '{' %}
{% for variant in product.variants %}
  {% assign pb = variant.metafields.psrestful.part_price_array.value | json %}
  {% assign variant_price_breaks = variant_price_breaks
      | append: '"' | append: variant.id | append: '":' | append: pb %}
  {% unless forloop.last %}
    {% assign variant_price_breaks = variant_price_breaks | append: ',' %}
  {% endunless %}
{% endfor %}
{% assign variant_price_breaks = variant_price_breaks | append: '}' %}

<div id="variant-data"
     data-variant-id="{{ current_variant.id }}"
     data-product-id="{{ product.id }}"
     data-shop-currency="{{ shop.currency }}"
     data-volume-mode="{{ settings.promosync_volume_mode | default: 'variant' }}"
     data-variants-price-breaks="{{ variant_price_breaks | escape }}">
</div>
```

```js
const variantData = document.querySelector('#variant-data');
const money = new Intl.NumberFormat(document.documentElement.lang || 'en', {
  style: 'currency', currency: variantData.dataset.shopCurrency,
});
const formatCents = cents => money.format(cents / 100);   // tier cents are in the store currency

function updateVariantPricing(newVariant) {
  const data = JSON.parse(variantData.getAttribute('data-variants-price-breaks'));
  const tiers = data[newVariant.id];
  if (tiers && tiers.length > 0) renderVolumePricing(tiers, formatCents);
}

function matchTier(tiers, qty) {
  let best = null;
  for (const t of tiers) if (qty >= t.quantityMin) best = t;
  return best;
}

// Per Product: the quantity that decides the tier includes what the cart already holds for this
// product. Await this before matchTier when the mode is 'product'.
// Per Variant: the input quantity. Checkout can match on more (the add may merge into a cart line of
// this variant, or another line of it may be larger), never on less, so the page never shows a
// lower price than checkout charges.
async function tierQuantity(inputQty) {
  if (variantData.dataset.volumeMode !== 'product') return inputQty;
  const cart = await (await fetch('/cart.js')).json();
  const productId = Number(variantData.dataset.productId);
  const inCart = cart.items.filter(i => i.product_id === productId).reduce((n, i) => n + i.quantity, 0);
  return inputQty + inCart;
}
```

### Currency

`part_price_array`, `blank_part_price_array`, `sample_price` and the decoration ladders are integer cents in the **store's base currency** (`shop.currency`). Shopify Markets converts `variant.price`, `item.original_price` and `cart.total_price` into the buyer's presentment currency, but never converts metafield values. So on a multi-currency store (a Canadian distributor selling in CAD and USD, for example):

- Render tier cents with `money` only when `cart.currency.iso_code == shop.currency`. Otherwise either hide the PromoSync tier math and let the native price and the checkout discount speak, or label the tier table as being in the base currency.
- Never compare tier cents with `item.original_price` or `variant.price` in a presentment currency; the numbers are in different units.
- The JS formatter above must use `shop.currency`, not `cart.currency`, for the same reason.
- Confirm the Quantity Price Breaks discount on a test checkout in each presentment currency before promising it.

```liquid
{%- if cart.currency.iso_code == shop.currency -%}
  {%- comment -%} PromoSync tier table, cart line tier price, adjusted total {%- endcomment -%}
{%- else -%}
  <span class="price">{{ item.original_price | money }}</span>
{%- endif -%}
```

---

## Minimum quantity (`psrestful.minimum_quantity`)

### Read in Liquid

```liquid
{%- assign min_qty = product.metafields.psrestful.minimum_quantity | default: 1 -%}
<input
  type="number"
  name="quantity"
  min="{{ min_qty }}"
  value="{{ min_qty }}"
  step="1">
```

### Show a notice above the quantity input

```liquid
{%- if product.metafields.psrestful.minimum_quantity and product.metafields.psrestful.minimum_quantity > 1 -%}
  <p class="product__min-qty-notice">
    Minimum order: {{ product.metafields.psrestful.minimum_quantity }} units
  </p>
{%- endif -%}
```

### Enforcement

The PromoSync Pricing Engine embed enforces the minimum on the input client-side. If you're building a custom quantity component, replicate that logic:

```js
const min = parseInt(inputEl.dataset.min || "1", 10);
inputEl.addEventListener("change", () => {
  if (parseInt(inputEl.value, 10) < min) inputEl.value = min;
});
```

---

## Location decorations, display only (`psrestful.location_decorations`)

> These patterns render decoration **names** and write `properties[Location]` / `properties[Decoration]`.
> They do **not** price the decoration. For setup / run / extra-color / extra-location / PMS pricing and
> multi-line cart-add, use the enriched `*VariantId` fields; see "Decoration pricing (enriched
> `location_decorations`)" below and `decoration-pricing.md`.

### Read in Liquid

```liquid
{%- assign loc_decos = product.metafields.psrestful.location_decorations.value -%}
{%- if loc_decos.size > 0 -%}
  {%- for loc in loc_decos -%}
    <h3>{{ loc.locationName }}</h3>
    <ul>
      {%- for deco in loc.decorations -%}
        <li>
          {{ deco.decorationName }}
          {%- if deco.maxImprintColors %} (up to {{ deco.maxImprintColors }} colors){%- endif -%}
          {%- if deco.priceIncludes %}, included{%- else %}, additional charge{%- endif -%}
        </li>
      {%- endfor -%}
    </ul>
  {%- endfor -%}
{%- endif -%}
```

### Cascading dropdowns → cart line item properties

The recommended pattern is to use the **PromoSync Decorations** theme app block with Display mode = `Dropdown selector`. If you must build it yourself:

```liquid
<select name="properties[Location]" required>
  <option value="">Select location</option>
  {%- for loc in product.metafields.psrestful.location_decorations.value -%}
    <option value="{{ loc.locationName | escape }}">{{ loc.locationName }}</option>
  {%- endfor -%}
</select>

<select name="properties[Decoration]" required disabled>
  <option value="">Select decoration</option>
</select>
```

```js
// Expose the full structure to JS
const locationData = {{ product.metafields.psrestful.location_decorations.value | json }};

locationSelect.addEventListener("change", () => {
  const loc = locationData.find(l => l.locationName === locationSelect.value);
  decorationSelect.innerHTML = '<option value="">Select decoration</option>';
  if (!loc) { decorationSelect.disabled = true; return; }
  for (const d of loc.decorations) {
    const opt = document.createElement("option");
    opt.value = d.decorationName;
    opt.textContent = d.decorationName +
      (d.maxImprintColors ? ` (${d.maxImprintColors} colors)` : "") +
      (d.priceIncludes ? "" : ", additional charge");
    if (d.default) opt.selected = true;
    decorationSelect.appendChild(opt);
  }
  decorationSelect.disabled = false;
});
```

The values end up as `properties[Location]` and `properties[Decoration]` on cart lines, visible in admin and order confirmations. Preserve them through cart templates.

---

## Decoration pricing (enriched `location_decorations`)

When PromoSync's **Location Decorations Enrichment** job has run, each decoration entry carries `*VariantId`
GIDs pointing at canonical decoration-product variants. The theme follows them to compute setup, run,
extra-color, extra-location and PMS charges and adds one cart line per applicable charge. On stores with
rush turned on, decorations can also carry `rushOptions` for an optional per-piece rush charge. Full model
and field reference: `decoration-pricing.md`. Below is the JS skeleton.

**The shipped `location-decorations` block does not do this**; it's custom code. Run charges use the
variant's `psrestful.part_price_array` (integer cents) and setup tiers use `psrestful.setup_tier_array`; the
rest use the variant's scalar `price`.

### Kind map + handle suffixes

```js
const KIND_FIELDS = [
  'setupFeeVariantId', 'setupTierVariantId', 'runChargeVariantId',
  'extraColorSetupVariantId', 'extraColorRunVariantId',
  'extraLocationSetupVariantId', 'extraLocationRunVariantId',
  'pmsMatchVariantId',
];
const KIND_HANDLE_SUFFIX = {
  setupFeeVariantId:           '-setup-fee',
  setupTierVariantId:          '-setup-tier',
  runChargeVariantId:          '-run-charge',
  extraColorSetupVariantId:    '-extra-color-setup',
  extraColorRunVariantId:      '-extra-color-run',
  extraLocationSetupVariantId: '-extra-location-setup',
  extraLocationRunVariantId:   '-extra-location-run',
  pmsMatchVariantId:           '-pms-match',
};
const slugify = s => s.trim().toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-+|-+$/g, '');
const numericId = gid => Number(gid.split('/').pop());
```

### Resolve a variant: prefer per-product GID, else canonical `default_variant_id`

```js
// Storefront API client `sf(query, vars)` returns parsed JSON.
const defaultCache = new Map(); // key: handle → resolved variant (or null)

async function resolveVariant(dec, field) {
  if (dec[field]) return { gid: dec[field] };           // per-product pricing, preferred

  const handle = slugify(dec.decorationName) + KIND_HANDLE_SUFFIX[field];
  if (defaultCache.has(handle)) return defaultCache.get(handle);

  const data = await sf(`
    query ($handle: String!) {
      product(handle: $handle) {
        metafield(namespace: "psrestful", key: "default_variant_id") {
          reference { ... on ProductVariant {
            id
            price { amount }
            partPrices: metafield(namespace: "psrestful", key: "part_price_array") { value }
            setupTiers: metafield(namespace: "psrestful", key: "setup_tier_array") { value }
          } }
        }
      }
    }`, { handle });

  const ref = data?.product?.metafield?.reference || null;
  const resolved = ref
    ? { gid: ref.id, priceCents: Math.round(parseFloat(ref.price.amount) * 100),
        ladder: ref.partPrices ? JSON.parse(ref.partPrices.value) : null,
        setupLadder: ref.setupTiers ? JSON.parse(ref.setupTiers.value) : null }
    : null;                                              // no default → charge doesn't apply
  defaultCache.set(handle, resolved);
  return resolved;
}
```

### Tier match + per-kind math

```js
function tierPriceCents(ladder, qty) {
  let chosen = ladder[0];
  for (const t of ladder) { if (t.quantityMin <= qty) chosen = t; else break; }
  return chosen.price;                                   // integer cents
}

// `prices` = { setupFeeVariantId: {priceCents}, setupTierVariantId: {priceCents, setupLadder},
//              runChargeVariantId: {priceCents, ladder}, ... }
// resolved earlier via resolveVariant() (skip any kind that resolved to null).
function decorationTotalCents(prices, { qty, chosenColors, includedColors, chosenLocations, decorationsIncluded, pmsColors, stitches }) {
  const extrasColors = Math.max(0, chosenColors - includedColors);
  const extrasLocs   = Math.max(0, chosenLocations - decorationsIncluded);
  const at = f => prices[f] ? prices[f].priceCents : 0;
  let total = 0;
  if (prices.setupTierVariantId && prices.setupTierVariantId.setupLadder) {
    const { uom, tiers } = prices.setupTierVariantId.setupLadder;            // one-time, by colors or stitches
    const units = uom === 'Stitches' ? (stitches || 0) : chosenColors;
    let chosen = tiers[0];
    for (const t of tiers) { if (t.minUnits <= units) chosen = t; else break; }
    total += chosen.price;
  } else {
    total += at('setupFeeVariantId');                                        // ×1, flat
  }
  if (prices.runChargeVariantId)
    total += tierPriceCents(prices.runChargeVariantId.ladder, qty) * qty;    // per unit
  total += at('extraColorSetupVariantId')    * extrasColors;                 // one-time
  total += at('extraColorRunVariantId')      * extrasColors * qty;           // per unit
  total += at('extraLocationSetupVariantId') * extrasLocs;                   // one-time
  total += at('extraLocationRunVariantId')   * extrasLocs * qty;             // per unit
  total += at('pmsMatchVariantId')           * pmsColors;                    // flat, per order
  return total;                                                              // cents
}
```

`includedColors` comes from supplier config (default `1`); `decorationsIncluded` is on the location entry.
If `dec.priceIncludes === true`, skip the setup/run terms (extras/PMS may still apply).

### Multi-line cart-add

One cart line per charge, every charge line tied to the product line through `_promosync_parent`. Per-extra
run charges get one line per extra color or location at the product quantity, kept apart by
`_promosync_unit` (Shopify merges lines whose variant and properties are identical).

```js
async function addDecoratedToCart({ physicalVariantId, dec, prices, qty, extrasColors, extrasLocs, pmsColors, rushOption, selection }) {
  const link = (charge, extra) => ({
    _promosync_parent: physicalVariantId,
    _promosync_charge: charge,
    ...(extra ? { _promosync_unit: extra } : {}),
  });
  const items = [{ id: physicalVariantId, quantity: qty, properties: selection }]; // Location, Decoration, Colors…
  const push = (field, quantity, props) => {
    if (prices[field] && quantity > 0) items.push({ id: numericId(prices[field].gid), quantity, properties: props });
  };
  if (!dec.priceIncludes) {
    if (prices.setupTierVariantId) push('setupTierVariantId', 1, link('setup_tier'));
    else push('setupFeeVariantId', 1, link('setup_fee'));
    push('runChargeVariantId', qty, link('run_charge'));   // same quantity as the product line, always
  }
  push('extraColorSetupVariantId', extrasColors, link('extra_color_setup'));
  for (let n = 1; n <= extrasColors; n++) push('extraColorRunVariantId', qty, link('extra_color_run', n + 1));
  push('extraLocationSetupVariantId', extrasLocs, link('extra_location_setup'));
  for (let n = 1; n <= extrasLocs; n++) push('extraLocationRunVariantId', qty, link('extra_location_run', n + 1));
  push('pmsMatchVariantId', pmsColors, link('pms_match'));
  if (rushOption) {                                        // {name, variantId} from dec.rushOptions, or null
    items[0].properties = { ...items[0].properties, Rush: rushOption.name };
    items.push({ id: numericId(rushOption.variantId), quantity: qty,   // per piece, like the run charge
                 properties: { ...link('rush'), _promosync_option: rushOption.name } });
  }

  await fetch('/cart/add.js', {
    method: 'POST', headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ items }),
  });
}
```

**What checkout charges.** With **Enable Volume Pricing** on in PromoSync, the Quantity Price Breaks
Function discounts the run-charge line to its tier (the run-charge variant carries `part_price_array`), on
any Shopify plan. With it off, checkout charges the run-charge variant's headline (qty-1) price and the
merchant reconciles at order time. Setup tiers (`setup_tier_array`) are display-only at checkout: a discount
can only lower a price, so a multi-color setup is charged at the one-color price unless the merchant uses a
draft order or adjusts the order. The flat charges are charged correctly by quantity. A rush line is
discounted like a run-charge line: its variant carries `part_price_array`. Details in
`decoration-pricing.md`, section 6.

### Keep charge lines in step with the product line

Shopify treats every cart line as independent. Without this, a buyer who changes the tee from 144 to 200
in the cart keeps paying run charges on 144, and a buyer who deletes the tee keeps the setup fee. Hook the
cart page's quantity change for product lines, then update or remove the children:

```js
// Charge kinds that follow the product quantity; the rest are flat and keep their own quantity.
const PER_UNIT = new Set(['run_charge', 'extra_color_run', 'extra_location_run', 'rush']);

async function syncChargeLines(parentVariantId, newQty) {
  const cart = await (await fetch('/cart.js')).json();
  const children = cart.items.filter(i =>
    i.properties && String(i.properties._promosync_parent) === String(parentVariantId));
  for (const child of children) {
    const target = newQty === 0 ? 0
      : (PER_UNIT.has(child.properties._promosync_charge) ? newQty : child.quantity);
    if (target === child.quantity) continue;
    await fetch('/cart/change.js', {
      method: 'POST', headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ id: child.key, quantity: target }),
    });
  }
}

// Dawn-family cart items: run after the theme's own /cart/change.js call for the product line.
document.addEventListener('change', async (e) => {
  const input = e.target.closest('.cart-item input[name="updates[]"]');
  if (!input) return;
  const row = input.closest('.cart-item');
  const variantId = row && row.dataset.variantId;   // add data-variant-id="{{ item.variant_id }}" to the row
  if (variantId) await syncChargeLines(variantId, parseInt(input.value, 10) || 0);
});
```

In the cart Liquid, render charge lines under their product and without quantity controls, so the only way
to change a charge is through the product line:

```liquid
{%- if item.properties._promosync_parent -%}
  <li class="cart-item cart-item--charge">
    <span class="cart-item__name">{{ item.product.title }}{% if item.properties._promosync_option %}: {{ item.properties._promosync_option | escape }}{% endif %}</span>
    <span class="cart-item__qty">{{ item.quantity }} × {{ item.original_price | money }}</span>
  </li>
{%- else -%}
  {%- comment -%} the theme's normal cart line with its quantity input {%- endcomment -%}
{%- endif -%}
```

`item.properties._promosync_parent` is readable in Liquid even though the underscore hides the property from
Dawn's default property list and from checkout.

### Rush options

Only on stores where PromoSync support has turned rush on, and only on decorations whose `rushOptions` key
is present. Model and rules: `decoration-pricing.md`, section 8. Render the choice from `rushOptions`, never
from the Rush product's variants, and take each option's turnaround from its own charge in
`ppc_decorations` when the product has it, not from `rushLeadTime`.

```liquid
{%- liquid
  assign locs = product.metafields.psrestful.location_decorations.value
  assign ppc = product.metafields.psrestful.ppc_decorations.value
-%}
{%- for loc in locs -%}
  {%- for dec in loc.decorations -%}
    {%- if dec.rushOptions.size > 0 -%}
      {%- assign group = 'rush-' | append: loc.locationId | append: '-' | append: dec.decorationId -%}
      <fieldset class="rush-choice" data-location-id="{{ loc.locationId }}" data-decoration-id="{{ dec.decorationId }}">
        <legend>Production time</legend>
        <label><input type="radio" name="{{ group }}" value="" checked> Standard</label>
        {%- for option in dec.rushOptions -%}
          {%- comment -%} The option's own turnaround: the ppc_decorations charge with the same name {%- endcomment -%}
          {%- assign option_name = option.name | strip -%}
          {%- assign note = '' -%}
          {%- for ploc in ppc.locations -%}
            {%- if ploc.locationId == loc.locationId -%}
              {%- for pdec in ploc.decorations -%}
                {%- if pdec.decorationId == dec.decorationId -%}
                  {%- for charge in pdec.charges -%}
                    {%- assign charge_name = charge.chargeName | strip -%}
                    {%- if charge_name == option_name -%}{%- assign note = charge.chargeDescription -%}{%- endif -%}
                  {%- endfor -%}
                {%- endif -%}
              {%- endfor -%}
            {%- endif -%}
          {%- endfor -%}
          <label>
            <input type="radio" name="{{ group }}" value="{{ option.variantId }}" data-rush-name="{{ option.name | escape }}">
            {{ option.name }}
            {%- if note != blank %} <span class="rush-choice__note">{{ note | escape }}</span>{% endif %}
            <span class="rush-choice__price" data-rush-price></span>
          </label>
        {%- endfor -%}
      </fieldset>
    {%- endif -%}
  {%- endfor -%}
{%- endfor -%}
```

Show only the fieldset for the decoration the shopper picked. Rush variants carry the storefront-readable
`psrestful.part_price_array`, so JS prices each option from its tiers, with the same `sf()` client and
`tierPriceCents()` as above:

```js
async function rushLadder(variantGid) {
  const data = await sf(`
    query ($id: ID!) {
      node(id: $id) { ... on ProductVariant {
        price { amount }
        partPrices: metafield(namespace: "psrestful", key: "part_price_array") { value }
      } }
    }`, { id: variantGid });
  const v = data?.node;
  if (!v) return null;                                  // variant not readable: don't offer the option
  return v.partPrices ? JSON.parse(v.partPrices.value)
                      : [{ quantityMin: 1, price: Math.round(parseFloat(v.price.amount) * 100) }];
}

async function priceRushChoices(qty, formatCents) {    // formatCents: the store-currency formatter above
  for (const input of document.querySelectorAll('.rush-choice input[data-rush-name]')) {
    const ladder = input.dataset.ladder ? JSON.parse(input.dataset.ladder) : await rushLadder(input.value);
    if (!ladder) { input.closest('label').remove(); continue; }
    input.dataset.ladder = JSON.stringify(ladder);
    input.closest('label').querySelector('[data-rush-price]').textContent =
      `+${formatCents(tierPriceCents(ladder, qty))} per piece`;
  }
}

// The picked option, or null for the standard turnaround. Pass it to addDecoratedToCart.
function chosenRushOption(fieldset) {
  const input = fieldset && fieldset.querySelector('input:checked[data-rush-name]');
  return input ? { name: input.dataset.rushName, variantId: input.value } : null;
}
```

Re-run `priceRushChoices` when the quantity changes (with the tier quantity from "Match the store's volume
pricing mode"). Tier cents are in the store's base currency; see "Currency" for multi-currency stores.

### Decoration details from `ppc_decorations` (display only)

`psrestful.ppc_decorations` is opt-in and Liquid only, so check for it and render server-side. It holds the
supplier's List prices as decimal strings in the supplier's currency (`ppc.currency`), which can differ from
the store's. Use it for what the shopper reads; the cart charges the charge variants from
`location_decorations`. Shape and rules: `metafields.md`, "`ppc_decorations` (product)".

```liquid
{%- assign ppc = product.metafields.psrestful.ppc_decorations.value -%}
{%- if ppc and ppc.locations.size > 0 -%}
  {%- for loc in ppc.locations -%}
    {%- for dec in loc.decorations -%}
      <details class="decoration-details">
        <summary>{{ loc.locationName | strip }}: {{ dec.decorationName }}</summary>
        {%- if dec.decorationWidth and dec.decorationHeight -%}
          <p>Imprint area: {{ dec.decorationWidth }} x {{ dec.decorationHeight }}</p>
        {%- endif -%}
        {%- if dec.leadTime -%}<p>Production time: {{ dec.leadTime }} days</p>{%- endif -%}
        <ul>
          {%- for charge in dec.charges -%}
            <li>
              {{ charge.chargeName }}
              {%- if charge.chargeDescription != blank %}: {{ charge.chargeDescription | escape }}{% endif %}
              {%- comment -%} List prices in the supplier's currency, for reference {%- endcomment -%}
              {%- for tier in charge.prices -%}
                <br>{{ tier.xMinQty }}+ pieces: {{ tier.price }} {{ ppc.currency }}
              {%- endfor -%}
            </li>
          {%- endfor -%}
        </ul>
      </details>
    {%- endfor -%}
  {%- endfor -%}
{%- endif -%}
```

- `decorationWidth` and `decorationHeight` are strings with no unit of their own, and `decorationUom` is not
  their unit (it can be `Colors`). Confirm the supplier's unit before printing one next to them.
- Charge names and descriptions are the supplier's own words, written for distributors as often as for
  shoppers. Skim a few products per supplier before showing them, the same caution as `marketing_points`.
- Don't print `rushLeadTime` as the turnaround of every rush option; see "Rush options".

---

## Variant gallery (`psrestful.gallery`), gated feature

**Important:** This metafield is present only on PromoSync plans that include the per-variant gallery (Trial, Business and Enterprise) and only when **Variant Grouping** is One Product (All Variants), not Split by Color. On all other shops the metafield is empty and the theme must fall back to native Shopify media.

The design principle:

> Treat `psrestful.gallery` as a progressive enhancement. If it's there, you can give shoppers a true per-variant gallery (e.g., 6 images of the Red variant from every angle, swapping to 6 images of the Blue variant on selection). If it's not, fall back to `product.media` + `variant.featured_media` and the page still looks fine.

Each entry in the list is a Shopify File object, typically a `MediaImage` (use `.image`). The first entry is the variant's featured image (same as `variant.featured_media`); subsequent entries are additional color-matched media, deduped.

### Detect availability + render

```liquid
{%- liquid
  assign vg = variant.metafields.psrestful.gallery.value
  assign has_variant_gallery = false
  if vg.size > 0
    assign has_variant_gallery = true
  endif
-%}

{%- if has_variant_gallery -%}
  {%- comment %} Gated feature available, render per-variant gallery {%- endcomment -%}
  <ul class="product__gallery product__gallery--variant" data-source="psrestful">
    {%- for media in vg -%}
      {%- if media.image -%}
        <li class="product__gallery-item">
          <img
            src="{{ media.image | image_url: width: 1200 }}"
            srcset="{{ media.image | image_url: width: 600 }} 600w,
                    {{ media.image | image_url: width: 1200 }} 1200w,
                    {{ media.image | image_url: width: 2000 }} 2000w"
            sizes="(min-width: 750px) 50vw, 100vw"
            alt="{{ media.image.alt | escape }}"
            loading="lazy"
            width="{{ media.image.width }}"
            height="{{ media.image.height }}">
        </li>
      {%- endif -%}
    {%- endfor -%}
  </ul>
{%- else -%}
  {%- comment %} Fallback: native Shopify media (lead = variant's featured if present) {%- endcomment -%}
  <ul class="product__gallery product__gallery--native" data-source="shopify">
    {%- if variant.featured_media -%}
      <li class="product__gallery-item">
        <img src="{{ variant.featured_media | image_url: width: 1200 }}"
             alt="{{ variant.featured_media.alt | escape }}"
             width="{{ variant.featured_media.preview_image.width }}"
             height="{{ variant.featured_media.preview_image.height }}"
             loading="eager" fetchpriority="high">
      </li>
    {%- endif -%}
    {%- for media in product.media -%}
      {%- if variant.featured_media and media.id == variant.featured_media.id -%}
        {%- continue -%}
      {%- endif -%}
      {%- if media.media_type == 'image' -%}
        <li class="product__gallery-item">
          <img src="{{ media | image_url: width: 1200 }}" alt="{{ media.alt | escape }}"
               width="{{ media.preview_image.width }}" height="{{ media.preview_image.height }}" loading="lazy">
        </li>
      {%- endif -%}
    {%- endfor -%}
  </ul>
{%- endif -%}
```

### Variant switching: dump all variants' galleries to JSON

Lets JS replace the gallery instantly on variant change, without an HTTP round-trip. **Skip the JSON dump entirely when no variant has a gallery**, keeps the payload small for free-tier shops.

```liquid
{%- liquid
  assign any_variant_has_gallery = false
  for v in product.variants
    if v.metafields.psrestful.gallery.value.size > 0
      assign any_variant_has_gallery = true
      break
    endif
  endfor
-%}

{%- if any_variant_has_gallery -%}
  {%- capture variant_galleries -%}
    {
      {%- for v in product.variants -%}
        "{{ v.id }}": [
          {%- assign vg = v.metafields.psrestful.gallery.value -%}
          {%- for media in vg -%}
            {%- if media.image -%}
              {
                "url": {{ media.image | image_url: width: 1600 | json }},
                "alt": {{ media.image.alt | default: '' | json }},
                "w": {{ media.image.width }},
                "h": {{ media.image.height }}
              }{%- unless forloop.last %},{% endunless -%}
            {%- endif -%}
          {%- endfor -%}
        ]{%- unless forloop.last %},{% endunless -%}
      {%- endfor -%}
    }
  {%- endcapture -%}
  <script type="application/json" id="ps-variant-galleries">{{ variant_galleries }}</script>
{%- endif -%}
```

```js
// Listen for variant change (Dawn/Trade emit a custom event; adapt as needed).
const galleriesEl = document.getElementById('ps-variant-galleries');
const galleries = galleriesEl ? JSON.parse(galleriesEl.textContent) : null;

function renderVariantGallery(variantId) {
  if (!galleries) return false; // feature not present, let native gallery handle it
  const items = galleries[variantId];
  if (!items || items.length === 0) return false;

  const ul = document.querySelector('.product__gallery');
  if (!ul) return false;

  ul.innerHTML = items.map(it => `
    <li class="product__gallery-item">
      <img src="${it.url}" alt="${it.alt}" width="${it.w}" height="${it.h}" loading="lazy">
    </li>
  `).join('');
  return true;
}

document.addEventListener('variant:change', (e) => {
  const v = e.detail && e.detail.variant;
  if (v) renderVariantGallery(v.id);
});
```

### Common gotchas

1. **Always check `.size > 0` before iterating.** When the gate is closed, `.value` is nil and `.size` is 0; iterating is safe but rendering empty `<ul>` is ugly.
2. **Don't compare against `product.media` count to "detect" the feature.** Use the metafield itself. A free-tier shop with 10 native media files is not the same as a paid-tier shop with 10 variant-gallery entries.
3. **Index 0 of the gallery is already the variant's featured image**, don't render `variant.featured_media` *and* the full gallery, you'll double up. If you want a hero+thumbnails layout, treat `gallery[0]` as the hero and `gallery[1..]` as thumbnails.
4. **`list.file_reference` can technically hold non-image files** (PromoSync currently only writes images, but Liquid doesn't enforce it). Use `if media.image` as a type guard before treating it as an image.
5. **Storefront access must be enabled** on the metafield definition for the theme to read it. If you see no data on a known-paid-tier shop, that's the first thing to check.
6. **Split by Color shops never get this metafield, even on qualifying plans**, because each color is already a separate product. Don't promise a per-variant gallery to a merchant on that grouping; the fallback path is what they'll always see.
7. **Gallery contents are supplier-specific.** PromoSync matches media by part id first, then by color; for suppliers whose media is tagged by part id only it never falls back to color, so those galleries are shorter. An empty gallery on a qualifying shop can be legitimate (the supplier didn't tag the media that way) rather than a bug. See `metafields.md`, "How PromoSync matches supplier media to variants".

---

## Blank / Decorated / Sample purchase flows (gated trio)

**Important:** The blank/sample metafields (`blank_minimum_quantity`, `blank_part_price_array`, `sample_price`) are present only on shops where PSRESTful support has enabled **Blank / Sample Sales** and the **Default Configuration Type** is Decorated. On Blank-default shops the regular `minimum_quantity` and `part_price_array` already are the blank values, so the `blank_*` keys aren't written.

**Checkout limitation, read before building this:** PromoSync's Quantity Price Breaks Function reads only `part_price_array`, so **Blank and Sample lines are charged at the variant's Shopify price at checkout**, not at the blank tier or sample price the theme shows. A store that takes payment at checkout should keep Blank and Sample as quote or request flows, or adjust the price at order processing, and the merchant must know this before the selector goes live.

The pattern below lets a theme offer three purchase modes side-by-side on a single product page:

| Mode | Min qty source | Tier pricing source | Single-unit shortcut |
|---|---|---|---|
| **Decorated** (always available) | `product.metafields.psrestful.minimum_quantity` | `variant.metafields.psrestful.part_price_array` | n/a, decoration mins are typically ≥ 6 |
| **Blank** (gated) | `product.metafields.psrestful.blank_minimum_quantity` | `variant.metafields.psrestful.blank_part_price_array` | n/a |
| **Sample** (gated, conditional) | always 1 | n/a, single unit | `variant.metafields.psrestful.sample_price` (cents) |

The Sample mode is only valid when `sample_price` is present, that flag means the supplier offers a qty-1 blank tier. If `sample_price` is nil, do not render the Sample option.

### Feature-detect the gate

```liquid
{%- liquid
  assign dec_min = product.metafields.psrestful.minimum_quantity | default: 1
  assign dec_tiers = variant.metafields.psrestful.part_price_array.value
  assign blank_min = product.metafields.psrestful.blank_minimum_quantity
  assign blank_tiers = variant.metafields.psrestful.blank_part_price_array.value
  assign sample_cents = variant.metafields.psrestful.sample_price

  assign supports_blank = false
  if blank_min or blank_tiers.size > 0
    assign supports_blank = true
  endif

  assign supports_sample = false
  if sample_cents
    assign supports_sample = true
  endif
-%}
```

Use `supports_blank` / `supports_sample` to conditionally render those tabs/buttons. **Never assume the gate is open**, always check.

### Three-mode selector (cards/radios)

```liquid
<fieldset class="config-type-selector" data-config-selector>
  <legend>Choose configuration</legend>

  <label class="config-type-option config-type-option--decorated">
    <input type="radio" name="properties[Configuration]" value="Decorated"
           data-min-qty="{{ dec_min }}" data-mode="decorated" checked>
    <span class="config-type-option__title">Decorated</span>
    <span class="config-type-option__hint">Custom imprint · min {{ dec_min }} units</span>
  </label>

  {%- if supports_blank -%}
    <label class="config-type-option config-type-option--blank">
      <input type="radio" name="properties[Configuration]" value="Blank"
             data-min-qty="{{ blank_min | default: 1 }}" data-mode="blank">
      <span class="config-type-option__title">Blank</span>
      <span class="config-type-option__hint">No imprint · min {{ blank_min | default: 1 }} units</span>
    </label>
  {%- endif -%}

  {%- if supports_sample -%}
    <label class="config-type-option config-type-option--sample">
      <input type="radio" name="properties[Configuration]" value="Sample"
             data-min-qty="1" data-mode="sample" data-sample-price="{{ sample_cents }}">
      <span class="config-type-option__title">Sample</span>
      <span class="config-type-option__hint">
        Single unit, blank · {{ sample_cents | money }}
      </span>
    </label>
  {%- endif -%}
</fieldset>
```

The `properties[Configuration]` line item property is what flows into cart, checkout, order admin, and order emails. Pick whatever convention the merchant prefers (`Mode`, `Type`, etc.); keep it consistent across the theme. Hide the location-decorations block when mode is `Blank` or `Sample`, there's nothing to decorate.

### Per-mode price + min-qty update on selection

```js
const selector = document.querySelector('[data-config-selector]');
const qtyInput = document.querySelector('input[name="quantity"]');
const priceEl  = document.querySelector('[data-product-price]');
const money    = new Intl.NumberFormat(document.documentElement.lang || 'en', {
  style: 'currency', currency: {{ shop.currency | json }},   // tier cents are in the store currency
});

// Cached tier arrays for the active variant; refresh on variant change.
let tiers = {
  decorated: {{ dec_tiers | json }},
  blank: {{ blank_tiers | default: '[]' | json }},
  samplePrice: {{ sample_cents | default: 'null' }},
};

function matchTier(arr, qty) {
  let best = null;
  for (const t of (arr || [])) if (qty >= t.quantityMin) best = t;
  return best;
}

selector.addEventListener('change', (e) => {
  const input = e.target;
  if (input.name !== 'properties[Configuration]') return;

  const mode = input.dataset.mode;
  const min  = parseInt(input.dataset.minQty || '1', 10);

  qtyInput.min = min;
  if (parseInt(qtyInput.value, 10) < min) qtyInput.value = min;

  // Recompute and display unit price for the chosen mode.
  let unitCents = null;
  if (mode === 'sample') {
    unitCents = tiers.samplePrice;
  } else {
    const arr = mode === 'blank' ? tiers.blank : tiers.decorated;
    const t = matchTier(arr, parseInt(qtyInput.value, 10));
    if (t) unitCents = t.price;
  }
  if (unitCents != null) {
    priceEl.textContent = money.format(unitCents / 100);
  }
});
```

(Liquid → JS price math is shown here for clarity. If you want server-side accuracy, render per-mode prices in Liquid and just toggle visibility on selection.)

### Cart line: render the right price per configuration

The Quantity Price Breaks Function only knows about `psrestful.part_price_array`. **It does not apply the blank or sample price at checkout**, so Blank and Sample lines are charged at the variant's Shopify price. The merchant adjusts the price at order processing, or keeps these modes as quote or request flows. The theme's role is display plus line item property tagging.

For the theme's *visual* cart display, branch on the line item's `Configuration` property:

```liquid
{%- liquid
  assign tier_qty = 0
  for line in cart.items
    if settings.promosync_volume_mode == 'product'
      if line.product.id == item.product.id
        assign tier_qty = tier_qty | plus: line.quantity
      endif
    elsif line.variant_id == item.variant_id and line.quantity > tier_qty
      assign tier_qty = line.quantity
    endif
  endfor

  assign cfg = item.properties['Configuration']
  assign unit_cents = nil

  if cfg == 'Sample'
    assign unit_cents = item.variant.metafields.psrestful.sample_price
  elsif cfg == 'Blank'
    assign blank_tiers = item.variant.metafields.psrestful.blank_part_price_array.value
    for tier in blank_tiers
      if tier_qty >= tier.quantityMin
        assign unit_cents = tier.price
      endif
    endfor
  else
    comment
      Decorated (default): the standard tier match
    endcomment
    assign dec_tiers = item.variant.metafields.psrestful.part_price_array.value
    for tier in dec_tiers
      if tier_qty >= tier.quantityMin
        assign unit_cents = tier.price
      endif
    endfor
  endif
-%}

{%- if unit_cents -%}
  <strong class="cart-item__unit">{{ unit_cents | money }}/ea</strong>
  {%- if cfg and cfg != 'Decorated' -%}
    <span class="cart-item__config-badge cart-item__config-badge--{{ cfg | downcase }}">{{ cfg }}</span>
  {%- endif -%}
{%- else -%}
  <span class="price">{{ item.original_price | money }}</span>
{%- endif -%}
```

### Sample-mode-specific UX

- **Force quantity to 1 and disable the qty input** when the Sample radio is selected, anything > 1 isn't Sample, it's Blank-tier-1.
- **Render `sample_price` directly on the selector card** (as in the radio markup above) so the customer sees the exact cost before clicking.
- **Hide volume pricing UI** (tier table, "save more in bulk" callouts) when Sample is selected, irrelevant for a single-unit order.
- **Add a short helper string** like "Single-unit blank for evaluation, no minimum, no decoration" so customers understand what Sample means in this context.

### Gotchas

1. **Always feature-detect both gates separately.** `supports_blank` does not imply `supports_sample`, a product can have a blank tier array starting at qty 6, in which case blank is offered but sample is not. PromoSync only writes `sample_price` when the lowest tier of `blank_part_price_array` has `quantityMin == 1`.
2. **Don't fabricate a sample price** from the cheapest blank tier when `sample_price` is nil. If the supplier didn't offer qty-1, the merchant can't fulfill it.
3. **`part_price_array` semantics differ across shops.** On a Decorated-default shop with the gate open, `part_price_array` = decorated tiers and `blank_part_price_array` = blank tiers. On any other shop, `part_price_array` already *is* the blank tiers and `blank_part_price_array` is absent. Theme code that simply reads `part_price_array` works correctly in both cases for the default mode, but blank/sample tabs must check for the metafield's existence before rendering.
4. **The Quantity Price Breaks Function does not apply blank or sample prices at checkout.** It only reads `psrestful.part_price_array`, so Blank and Sample lines are charged at the variant's Shopify price. Say so to the merchant before the selector goes live; the theme's role is display plus line item property tagging.
5. **Preserve `properties[Configuration]`** through cart, checkout, and order. Order admin and order confirmation emails should show which configuration was purchased.
6. **Decorations block must be hidden in Blank/Sample mode.** Selecting a blank with `properties[Location]=Front Chest` is a contradiction, guard against it in JS by listening for the configuration change and clearing/disabling those selects.

---

## Supplier / brand / classification metafields

```liquid
{%- assign supplier = product.metafields.psrestful.supplier_code -%}
{%- assign brand = product.metafields.psrestful.brand -%}
{%- assign material = product.metafields.psrestful.primary_material -%}
{%- assign lead_time = product.metafields.psrestful.lead_time -%}

{%- if lead_time -%}
  <p class="product__lead-time">Ships in ~{{ lead_time }} business days</p>
{%- endif -%}
```

---

## Cautions and compliance flags

```liquid
{%- if product.metafields.psrestful.is_caution -%}
  <div class="product__caution" role="alert">
    {{ product.metafields.psrestful.caution_comment | newline_to_br }}
  </div>
{%- endif -%}

{%- if product.metafields.psrestful.is_hazmat -%}
  <span class="badge badge--hazmat">Hazardous material</span>
{%- endif -%}
```

---

## Color swatches (option-linked metaobjects)

PromoSync links the **Color option** to per-color `custom-color-swatch` metaobjects
(`label` + `hex_color`) and exposes them on the product as
`psrestful.color-swatches` (`list.metaobject_reference`). See `metafields.md` →
"Color swatches" for the full write pipeline. The theme side has two routes:

**Route A, native picker.** If your theme already renders Shopify's linked-option
swatches, nothing to do: the option is linked, swatches appear. But because the
metaobject is a **custom** type (not Shopify's standard color/pattern), the native
`option_value.swatch` object is **not** auto-populated, so Dawn-style
`{{ value.swatch.color }}` will be empty. Use Route B for a custom theme.

**Route B, read the metafield directly.** Build a name→hex map from the metaobject
list and match it to each Color option value by `label`.

> ⚠️ **Hyphenated key:** `psrestful.color-swatches` must use bracket access -
> `product.metafields.psrestful["color-swatches"]`, or Liquid reads the hyphen as
> minus (`color - swatches`).

```liquid
{%- assign swatches = product.metafields.psrestful["color-swatches"].value -%}

{%- for option in product.options_with_values -%}
  {%- assign oname = option.name | downcase -%}
  {%- if oname == 'color' or oname == 'colour' -%}
    <div class="color-swatches" role="radiogroup" aria-label="{{ option.name }}">
      {%- for value in option.values -%}
        {%- comment -%} Find this value's hex by matching the swatch label (Liquid has no push filter, so loop) {%- endcomment -%}
        {%- assign hex = '' -%}
        {%- for swatch in swatches -%}
          {%- if swatch.label == value.name -%}
            {%- assign hex = swatch.hex_color -%}
            {%- break -%}
          {%- endif -%}
        {%- endfor -%}
        <label class="color-swatch" title="{{ value.name | escape }}">
          <input type="radio" name="Color" value="{{ value.name | escape }}"{% if forloop.first %} checked{% endif %}>
          {%- if hex != blank -%}
            <span class="color-swatch__dot" style="background:{{ hex }};"></span>
          {%- else -%}
            {%- comment -%} No swatch metaobject for this color, fall back to a label {%- endcomment -%}
            <span class="color-swatch__name">{{ value.name }}</span>
          {%- endif -%}
        </label>
      {%- endfor -%}
    </div>
  {%- endif -%}
{%- endfor -%}
```

**Why match by `label`, not index:** option values and the metaobject list are not
guaranteed to share order, and a color may legitimately have **no** metaobject (no
hex from the supplier → skipped server-side). Always have the no-hex fallback -
don't assume every color value has a swatch.

> Many themes fake swatches with `style="background: {{ value | downcase | replace: ' ', '' }}"`,
> a CSS-color-name guess that fails for names like "Monterey Sage". Replace that with the snippet
> above, gated on `product.metafields.psrestful["color-swatches"].value.count > 0`, and keep the
> CSS-name guess as the fallback.

---

## Marketing points (product specs), `psrestful.marketing_points`

Raw supplier `ProductMarketingPointArray` (`[{pointType, pointCopy}]`). It is **not
normalized**, so read `metafields.md` → "`marketing_points` (product)" for the per-supplier
survey first. Always filter with an **allow-list** of `pointType`s. Never loop and print everything:
some suppliers send dozens of internal catalog attributes per product.

```liquid
{%- assign points = product.metafields.psrestful.marketing_points.value -%}
{%- if points and points.size > 0 -%}
  {%- comment -%}
    Customer-facing bullet types differ per supplier:
    Bullet Point (Peerless, Stromberg, Diamondback, WOWLine…), Feature (Primeline, Ariel,
    Gemline, Logomark), Highlight (HIT), BTH (Koozie Group). Extend after sampling a supplier's data.
    Untyped points (pointType null) are Showdown's one-line tagline, rendered as an intro.
  {%- endcomment -%}
  {%- assign bullet_types = 'Bullet Point,Feature,Highlight,BTH' | split: ',' -%}
  {%- assign spec_types = 'Material,Product Width (IN),Product Length (IN),Product Height (IN),Product Weight (LB)' | split: ',' -%}

  {%- capture tagline -%}
    {%- for point in points -%}
      {%- if point.pointType == blank -%}{{ point.pointCopy | escape }}{%- break -%}{%- endif -%}
    {%- endfor -%}
  {%- endcapture -%}

  {%- capture bullets -%}
    {%- for point in points -%}
      {%- if bullet_types contains point.pointType -%}
        {%- comment -%} Koozie's "Top markets: …" lines are distributor targeting {%- endcomment -%}
        {%- assign copy_start = point.pointCopy | slice: 0, 12 | downcase -%}
        {%- unless copy_start == 'top markets:' -%}
          <li>{{ point.pointCopy | escape }}</li>
        {%- endunless -%}
      {%- endif -%}
    {%- endfor -%}
  {%- endcapture -%}

  {%- capture specs -%}
    {%- for point in points -%}
      {%- if spec_types contains point.pointType -%}
        <tr><th scope="row">{{ point.pointType | escape }}</th><td>{{ point.pointCopy | escape }}</td></tr>
      {%- endif -%}
    {%- endfor -%}
  {%- endcapture -%}

  {%- if tagline != blank -%}
    <p class="product-tagline">{{ tagline }}</p>
  {%- endif -%}
  {%- if bullets != blank -%}
    <ul class="product-points">{{ bullets }}</ul>
  {%- endif -%}
  {%- if specs != blank -%}
    <table class="product-specs">{{ specs }}</table>
  {%- endif -%}
{%- endif -%}
```

### Gotchas
- **Absent is normal.** Many suppliers send nothing, and others fill it only for some products.
  Render nothing, or fall back to `product.description`. Don't show an empty "Specifications" tab.
- **Use `capture` + `!= blank`** as above, so a product whose points are all filtered out
  doesn't render an empty `<ul>`/tab heading.
- **Never print 0/1 flag types** (`Eco-Friendly`, `Woman Owned`, `PromoCares Collection`, …).
  `0` means "no".
- **Hide `Additional Info`, `Industry`, `Price`, `NOTE`, `Compliance`, `HTS *`** by default.
  They're distributor notes, target markets, compliance and customs data.
- **`pointType` can be `null`** (Showdown Displays sends exactly one untyped point, a short
  marketing tagline). That's why the snippet renders it as an intro `<p>`, not a bullet. `contains`
  never matches `null`, so it can't leak into the list.
- **Koozie Group's `BTH` points are real bullets**, but a few start with `Top markets:` (notes for
  distributors), and the snippet skips those. Some mention optional add-on charges, which is acceptable
  copy but can conflict with how the store prices options.
- **Liquid only.** The definition isn't storefront-exposed, so client-side Storefront API
  fetches return null. Render server-side.
- **Imported before the metafield existed (September 2026)?** The product won't have it until the
  merchant runs **Update Metafields** on it.
- Unit labels live inside `pointType` (`Product Width (IN)`). Strip the suffix with
  `| remove: ' (IN)'` if you want a cleaner label.

---

## List price (MSRP) against your price

Only on shops with **Save MSRP Metafields** on (see `metafields.md` → "MSRP"). The metafields hold the
supplier's list price in **currency units**, while `variant.price` is in **cents**, so convert before
comparing. Never write the MSRP into `compare_at_price`; the whole point of the metafield is to keep the
two apart.

### Product page: list price, your price, and the saving

```liquid
{%- liquid
  assign msrp = variant.metafields.psrestful.msrp.value
  assign msrp_cents = 0
  if msrp
    assign msrp_cents = msrp | times: 100 | round
  endif
-%}
{%- if msrp_cents > variant.price -%}
  {%- assign saving_cents = msrp_cents | minus: variant.price -%}
  {%- assign saving_pct = saving_cents | times: 100 | divided_by: msrp_cents -%}
  <div class="price-with-msrp">
    <span class="price-with-msrp__list">List price <s>{{ msrp_cents | money }}</s></span>
    <span class="price-with-msrp__yours">Your price {{ variant.price | money }}</span>
    <span class="price-with-msrp__saving">Save {{ saving_pct }}%</span>
  </div>
{%- else -%}
  <span class="price-with-msrp__yours">{{ variant.price | money }}</span>
{%- endif -%}
```

`variant.price` here is the **first-tier** price. When the tier-pricing block or your own tier table is on
the page, the quantity-adjusted price keeps coming from `part_price_array`; the MSRP line stays as the
reference. Re-run this on variant change, using the same variant-change listener as the gallery section's
"Variant switching" pattern: both the MSRP and the price can differ per size.

### Collection card: "from" price against the lowest list price

```liquid
{%- liquid
  assign msrp_min = product.metafields.psrestful.msrp_min.value
  assign msrp_min_cents = 0
  if msrp_min
    assign msrp_min_cents = msrp_min | times: 100 | round
  endif
-%}
<div class="card__price">
  {%- if msrp_min_cents > product.price_min -%}
    <s class="card__price-list">{{ msrp_min_cents | money }}</s>
  {%- endif -%}
  <span class="card__price-yours">From {{ product.price_min | money }}</span>
</div>
```

### Smart collections and filters

Because `msrp_min` is a product-level decimal with storefront access and smart-collection support, a
merchant can build collections such as "Premium gifts" with the condition **MSRP (lowest) is greater than
50** in the Shopify admin, with no theme code. Search & Discovery filters on the metafield work the same way.

### What not to do

- Do not show a list price when the metafield is empty. Empty means the supplier publishes no list price.
- Do not divide the MSRP by 100. It is already in dollars. Only the tier arrays and `sample_price` are in cents.
- Do not strike through when MSRP is at or below the selling price; some merchants price above list.

## Shipping weight and carton info

PromoSync writes a per-unit shipping weight onto every variant's inventory item (see `metafields.md` →
"Shipping weight"), so Shopify's weight-based and carrier-calculated rates already work. These snippets only
*display* that data. Never recompute shipping weight in the theme.

### Estimated shipping weight per cart line

`item.variant.weight` is always in grams; `weight_with_unit` formats it in the variant's unit.

```liquid
{%- comment -%} Inside the cart line-item loop. Hidden when PromoSync could not determine a weight. {%- endcomment -%}
{%- if item.variant.weight > 0 -%}
  {%- assign line_weight = item.variant.weight | times: item.quantity -%}
  <span class="cart-item__weight">
    Est. shipping weight: {{ line_weight | weight_with_unit: item.variant.weight_unit }}
  </span>
{%- endif -%}
```

### Total estimated weight in the cart footer

```liquid
{%- liquid
  assign cart_weight = 0
  for item in cart.items
    assign line_weight = item.variant.weight | times: item.quantity
    assign cart_weight = cart_weight | plus: line_weight
  endfor
-%}
{%- if cart_weight > 0 -%}
  <p class="cart__weight">Estimated shipping weight: {{ cart_weight | weight_with_unit }}</p>
{%- endif -%}
```

`cart.total_weight` gives the same number in grams without the loop; the loop is shown so it can skip lines
you do not want counted (for example decoration charge lines, see `decoration-pricing.md`).

### "Ships N per carton" on the product page

Reads the master carton from `shipping_package_array`. Values are strings, so coerce with `plus: 0`.

```liquid
{%- liquid
  assign cartons = variant.metafields.psrestful.shipping_package_array.value
  assign carton_qty = 0
  assign carton_weight = 0
  assign carton_uom = ''
  for pack in cartons
    assign qty = pack.quantity | plus: 0
    if qty > carton_qty
      assign carton_qty = qty
      assign carton_weight = pack.weight | plus: 0
      assign carton_uom = pack.weightUom | downcase
    endif
  endfor
-%}
{%- if carton_qty > 0 -%}
  <p class="product__carton">
    Ships {{ carton_qty }} per carton{% if carton_weight > 0 %}, about {{ carton_weight }} {{ carton_uom }} per carton{% endif %}
  </p>
{%- endif -%}
```

Pair this with the minimum quantity notice: distributors often want to nudge buyers toward full-carton
quantities, and `carton_qty` is the number to suggest.

### Product dimensions row

```liquid
{%- assign dim = variant.metafields.psrestful.dimension.value -%}
{%- if dim and dim.width and dim.height -%}
  <p class="product__dimensions">
    {{ dim.width }} x {{ dim.height }}{% if dim.depth %} x {{ dim.depth }}{% endif %} {{ dim.dimensionUom | downcase }}
    {%- if dim.weight and dim.weight != "0" %}, {{ dim.weight }} {{ dim.weightUom | downcase }}{% endif %}
  </p>
{%- endif -%}
```

## Debugging tips

0. **Before touching Liquid, confirm the data exists.** Open the product in Shopify admin and check its `psrestful.*` metafields. If the product or a variant is missing, or the merchant got a PromoSync result email, start with `notifications.md`; the cause is usually an import skip, a held price, or a supplier data gap, not the theme.

1. **Metafield returns nothing?** Check that storefront access is enabled on the metafield definition in Shopify admin. PromoSync may write the value, but `product.metafields.*` won't expose it to the storefront unless the definition allows it.
2. **Use `| json` in Liquid to dump a value to HTML for inspection:** `<script>window.__ps_debug = {{ product.metafields.psrestful.location_decorations.value | json }};</script>`
3. **Check write status via admin:** `Products → [product] → Metafields`, should show `psrestful.*` entries.
4. **`.value` matters for JSON metafields:** `product.metafields.psrestful.location_decorations` (raw metafield object) vs `.value` (parsed JSON). Always use `.value` to iterate.
5. **Run `shopify theme check` after every Liquid change.**
