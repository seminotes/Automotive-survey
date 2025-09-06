# Automotive-survey <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Car Preference Interactive Game</title>
<style>
    body { font-family: Arial, sans-serif; padding: 20px; background: #f0f0f0; }
    h1 { color: #333; text-align: center; }
    .container { max-width: 600px; margin: auto; background: #fff; padding: 20px; border-radius: 10px; box-shadow: 0 2px 8px rgba(0,0,0,0.2); }
    label { display: block; margin: 10px 0 5px; font-weight: bold; }
    select, button { width: 100%; padding: 8px; margin-bottom: 15px; font-size: 16px; }
    button { background-color: #007BFF; color: white; border: none; cursor: pointer; border-radius: 5px; }
    button:hover { background-color: #0056b3; }
    #summary { margin-top: 20px; padding: 15px; background: #f9f9f9; border-radius: 8px; }
</style>
</head>
<body>

<h1>Car Preference Interactive Game</h1>
<div class="container">

<label for="make">Select Make:</label>
<select id="make">
    <option value="">--Choose Make--</option>
</select>

<label for="model">Select Model:</label>
<select id="model" disabled>
    <option value="">--Choose Model--</option>
</select>

<label for="year">Select Year:</label>
<select id="year" disabled>
    <option value="">--Choose Year--</option>
</select>

<label for="body">Select Body Style:</label>
<select id="body">
    <option value="">--Choose Body Style--</option>
</select>

<label for="color">Select Color:</label>
<select id="color">
    <option value="">--Choose Color--</option>
</select>

<label for="engine">Select Engine Size:</label>
<select id="engine">
    <option value="">--Choose Engine--</option>
</select>

<button id="submit">Show My Selection</button>

<div id="summary"></div>
</div>

<script>
// Car Data (simplified demo, you can expand with all 2015-2025 models)
const carData = {
    "Toyota": ["Corolla", "Camry", "RAV4", "Tacoma", "Prius"],
    "Honda": ["Civic", "Accord", "CR-V", "Pilot", "Fit"],
    "Ford": ["F-150", "Mustang", "Explorer", "Escape", "Edge"],
    "Chevrolet": ["Silverado", "Malibu", "Equinox", "Camaro", "Tahoe"],
    "Nissan": ["Altima", "Sentra", "Rogue", "Frontier", "Maxima"],
    "BMW": ["3 Series", "5 Series", "X3", "X5", "M4"],
    "Mercedes-Benz": ["C-Class", "E-Class", "GLC", "GLE", "A-Class"],
    "Audi": ["A3", "A4", "A6", "Q5", "Q7"],
    "Lexus": ["IS", "ES", "RX", "NX", "GX"],
    "Volkswagen": ["Golf", "Passat", "Jetta", "Tiguan", "Atlas"],
    "Hyundai": ["Elantra", "Sonata", "Tucson", "Santa Fe", "Kona"],
    "Kia": ["Forte", "Optima", "Sorento", "Sportage", "Stinger"],
    "Subaru": ["Impreza", "Legacy", "Outback", "Forester", "Crosstrek"],
    "Dodge": ["Charger", "Challenger", "Durango", "Journey", "Grand Caravan"],
    "Jeep": ["Wrangler", "Grand Cherokee", "Cherokee", "Compass", "Renegade"]
};

const bodyStyles = ["Coupe", "Sedan", "Truck", "SUV", "Hatchback"];
const colors = ["White", "Black", "Red", "Blue", "Grey"];
const engines = ["4-cylinder", "6-cylinder", "8-cylinder"];
const years = Array.from({length: 11}, (_, i) => 2015 + i);

// Populate Make Dropdown
const makeSelect = document.getElementById('make');
Object.keys(carData).forEach(make => {
    const option = document.createElement('option');
    option.value = make;
    option.textContent = make;
    makeSelect.appendChild(option);
});

// Populate Body, Color, Engine Dropdowns
const bodySelect = document.getElementById('body');
bodyStyles.forEach(b => { bodySelect.appendChild(new Option(b, b)); });

const colorSelect = document.getElementById('color');
colors.forEach(c => { colorSelect.appendChild(new Option(c, c)); });

const engineSelect = document.getElementById('engine');
engines.forEach(e => { engineSelect.appendChild(new Option(e, e)); });

// Make → Model
makeSelect.addEventListener('change', function() {
    const modelSelect = document.getElementById('model');
    modelSelect.innerHTML = '<option value="">--Choose Model--</option>';
    if(this.value) {
        carData[this.value].forEach(model => {
            modelSelect.appendChild(new Option(model, model));
        });
        modelSelect.disabled = false;
    } else {
        modelSelect.disabled = true;
    }
    document.getElementById('year').disabled = true;
});

// Model → Year
document.getElementById('model').addEventListener('change', function() {
    const yearSelect = document.getElementById('year');
    yearSelect.innerHTML = '<option value="">--Choose Year--</option>';
    if(this.value) {
        years.forEach(y => yearSelect.appendChild(new Option(y, y)));
        yearSelect.disabled = false;
    } else {
        yearSelect.disabled = true;
    }
});

// Show Summary
document.getElementById('submit').addEventListener('click', function() {
    const make = makeSelect.value;
    const model = document.getElementById('model').value;
    const year = document.getElementById('year').value;
    const body = bodySelect.value;
    const color = colorSelect.value;
    const engine = engineSelect.value;

    if(!make || !model || !year || !body || !color || !engine) {
        alert("Please complete all selections!");
        return;
    }

    document.getElementById('summary').innerHTML = `
        <h2>Your Car Preferences:</h2>
        <p><strong>Make:</strong> ${make}</p>
        <p><strong>Model:</strong> ${model}</p>
        <p><strong>Year:</strong> ${year}</p>
        <p><strong>Body Style:</strong> ${body}</p>
        <p><strong>Color:</strong> ${color}</p>
        <p><strong>Engine Size:</strong> ${engine}</p>
    `;
});
</script>

</body>
</html>
