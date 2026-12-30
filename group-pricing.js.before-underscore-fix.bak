
/* DAVID_GROUP_PRICING_V2 */
window.renderDavidGroupPricing = function(pkg) {
  const container = document.getElementById('safariGroupPricing');
  if (!container || !pkg) return;

  const basePrice = Number(String(pkg.price || '').replace(/[^0-9.]/g, ''));
  if (!Number.isFinite(basePrice) || basePrice <= 0) return;

  const currency = String(pkg.price).trim().startsWith('$') ? '$' : '';
  const money = value => window.DavidCurrency
    ? window.DavidCurrency.format(value)
    : currency + value.toLocaleString('en-US', {
        minimumFractionDigits: 0,
        maximumFractionDigits: 2
      });

  container.innerHTML = [
    '<section class="david-group-pricing">',
    '<div class="david-group-heading">',
    '<span class="david-group-kicker">TRAVEL TOGETHER, SAVE MORE</span>',
    '<h3>Group Safari Pricing</h3>',
    '<p>The more guests you bring, the less each person pays.</p>',
    '</div>',
    '<label class="david-group-label" for="davidGroupGuests">Number of guests</label>',
    '<div class="david-group-input">',
    '<button type="button" id="davidGroupMinus" aria-label="Decrease guests">−</button>',
    '<input id="davidGroupGuests" type="number" min="1" max="100" value="2">',
    '<button type="button" id="davidGroupPlus" aria-label="Increase guests">+</button>',
    '</div>',
    '<div class="david-group-discount" id="davidGroupDiscount"></div>',
    '<div class="david-group-results">',
    '<div><span>Price per person</span><strong id="davidGroupPerPerson"></strong></div>',
    '<div><span>Total group price</span><strong id="davidGroupTotal"></strong></div>',
    '</div>',
    '<p class="david-group-note" id="davidGroupNote"></p>',
    '</section>'
  ].join('');

  const input = document.getElementById('davidGroupGuests');

  function update() {
    let guests = Math.floor(Number(input.value));
    if (!Number.isFinite(guests)) guests = 1;
    guests = Math.max(1, Math.min(100, guests));
    input.value = guests;

    let discount = 0;
    if (guests >= 8) discount = 18;
    else if (guests >= 6) discount = 14;
    else if (guests >= 3) discount = 8;

    const personPrice = basePrice * (1 - discount / 100);
    const total = personPrice * guests;

    document.getElementById('davidGroupDiscount').textContent =
      discount ? discount + '% GROUP DISCOUNT' : 'No group discount';

    document.getElementById('davidGroupPerPerson').textContent = money(personPrice);
    document.getElementById('davidGroupTotal').textContent = money(total);
    document.getElementById('davidGroupNote').textContent =
      guests + ' guest' + (guests === 1 ? '' : 's') + ' · ' + discount + '% discount applied';
  }

  input.addEventListener('input', update);

  document.getElementById('davidGroupMinus').addEventListener('click', () => {
    input.value = Math.max(1, Number(input.value || 1) - 1);
    update();
  });

  document.getElementById('davidGroupPlus').addEventListener('click', () => {
    input.value = Math.min(100, Number(input.value || 1) + 1);
    update();
  });

  window.refreshDavidGroupPricing = update;
  update();
};


// DAVID_BOOKING_GROUP_PRICING_V1

window.getDavidGroupQuote = function(price, guestCount) {

  const basePrice = Number(
    String(price || '').replace(/[^0-9.]/g, '')
  );

  let guests = Math.floor(Number(guestCount));

  if (!Number.isFinite(guests)) guests = 1;

  guests = Math.max(1, Math.min(100, guests));

  let discount = 0;

  if (guests >= 8) discount = 18;
  else if (guests >= 6) discount = 14;
  else if (guests >= 3) discount = 8;

  const personPrice = basePrice * (1 - discount / 100);

  return {
    basePrice,
    guests,
    discount,
    personPrice,
    total: personPrice * guests
  };
};

window.formatDavidGroupMoney = function(value) {

  return window.DavidCurrency
    ? window.DavidCurrency.format(value)
    : '$' + Number(value).toLocaleString('en-US', {
        minimumFractionDigits: 0,
        maximumFractionDigits: 2
      });
};

window.updateDavidBookingPrice = function() {

  const packageData = window.davidBookingPackageData;

  const input = document.querySelector(
    '#davidBookingForm [name="guests"]'
  );

  const priceElement = document.getElementById(
    'davidBookingPrice'
  );

  if (!packageData || !priceElement || !input) return;

  const quote = window.getDavidGroupQuote(
    packageData.price,
    input.value
  );

  input.value = quote.guests;

  priceElement.textContent =
    window.formatDavidGroupMoney(quote.personPrice) +
    ' / person · Total: ' +
    window.formatDavidGroupMoney(quote.total);

  if (!input.dataset.davidPriceListener) {

    input.addEventListener(
      'input',
      window.updateDavidBookingPrice
    );

    input.dataset.davidPriceListener = 'true';
  }
};

