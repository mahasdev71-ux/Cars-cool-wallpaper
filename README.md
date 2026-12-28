# Cars-cool-wallpaper
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AUTO WALLS | Car Wallpapers</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #090909;
    color: white;
    font-family: Arial, sans-serif;
}

header {
    padding: 22px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: #111;
    position: sticky;
    top: 0;
    z-index: 10;
}

.logo {
    font-size: 25px;
    font-weight: bold;
    color: #ff3c00;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 20px;
}

.hero {
    text-align: center;
    padding: 85px 20px;
    background: linear-gradient(#0009,#000b),
    url('https://images.unsplash.com/photo-1503376780353-7e6692767b70?w=1600')
    center/cover;
}

.hero h1 {
    font-size: 48px;
    margin-bottom: 15px;
}

.hero p {
    color: #ddd;
    margin-bottom: 25px;
}

.search {
    width: 85%;
    max-width: 450px;
    padding: 15px;
    border: none;
    border-radius: 30px;
    outline: none;
    font-size: 16px;
}

.categories {
    text-align: center;
    padding: 30px 10px;
}

.categories button {
    padding: 10px 20px;
    margin: 5px;
    border: 1px solid #ff3c00;
    border-radius: 20px;
    background: transparent;
    color: white;
    cursor: pointer;
}

.categories button:hover {
    background: #ff3c00;
}

.section-title {
    padding: 20px 7%;
    font-size: 27px;
}

.gallery {
    padding: 15px 7% 50px;
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(230px,1fr));
    gap: 22px;
}

.card {
    background: #171717;
    border-radius: 12px;
    overflow: hidden;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-6px);
}

.card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
}

.card-content {
    padding: 15px;
}

.card h3 {
    margin-bottom: 12px;
}

.download {
    display: inline-block;
    background: #ff3c00;
    color: white;
    padding: 10px 16px;
    border-radius: 6px;
    text-decoration: none;
}

footer {
    text-align: center;
    background: #111;
    padding: 25px;
    color: #aaa;
}
</style>
</head>

<body>

<header>
    <div class="logo">AUTO WALLS</div>
    <nav>
        <a href="#">Home</a>
        <a href="#gallery">Wallpapers</a>
    </nav>
</header>

<section class="hero">
    <h1>DRIVE YOUR SCREEN</h1>
    <p>Discover stunning wallpapers for car lovers.</p>
    <input class="search" id="search"
    placeholder="Search BMW, Porsche, Lamborghini..."
    oninput="searchCars()">
</section>

<div class="categories">
    <button onclick="filterCars('all')">All Cars</button>
    <button onclick="filterCars('BMW')">BMW</button>
    <button onclick="filterCars('Porsche')">Porsche</button>
    <button onclick="filterCars('Lamborghini')">Lamborghini</button>
    <button onclick="filterCars('Ferrari')">Ferrari</button>
</div>

<h2 class="section-title" id="gallery">
    Featured Wallpapers
</h2>

<div class="gallery" id="galleryContainer"></div>

<footer>
    <p>© 2026 AUTO WALLS | Made for Car Lovers 🏁</p>
</footer>

<script>
const cars = [
{
name:"Porsche 911",
brand:"Porsche",
image:"https://images.unsplash.com/photo-1503376780353-7e6692767b70?w=1000"
},
{
name:"BMW M4",
brand:"BMW",
image:"https://images.unsplash.com/photo-1555215695-3004980ad54e?w=1000"
},
{
name:"Lamborghini",
brand:"Lamborghini",
image:"https://images.unsplash.com/photo-1511919884226-fd3cad34687c?w=1000"
},
{
name:"Ferrari Supercar",
brand:"Ferrari",
image:"https://images.unsplash.com/photo-1592198084033-aade902d1aae?w=1000"
},
{
name:"Luxury Sports Car",
brand:"Porsche",
image:"https://images.unsplash.com/photo-1492144534655-ae79c964c9d7?w=1000"
},
{
name:"BMW Performance",
brand:"BMW",
image:"https://images.unsplash.com/photo-1552519507-da3b142c6e3d?w=1000"
}
];

function displayCars(list) {
    const gallery = document.getElementById("galleryContainer");

    gallery.innerHTML = "";

    list.forEach(car => {
        gallery.innerHTML += `
        <div class="card">
            <img src="${car.image}" alt="${car.name}">
            <div class="card-content">
                <h3>${car.name}</h3>
                <a class="download"
                href="${car.image}"
                download="${car.name}.jpg"
                target="_blank">
                Download
                </a>
            </div>
        </div>`;
    });
}

function filterCars(brand) {
    document.getElementById("search").value = "";
    displayCars(brand === "all"
        ? cars
        : cars.filter(car => car.brand === brand));
}

function searchCars() {
    const value = document.getElementById("search")
        .value.toLowerCase();

    displayCars(cars.filter(car =>
        car.name.toLowerCase().includes(value) ||
        car.brand.toLowerCase().includes(value)
    ));
}

displayCars(cars);
</script>

</body>
</html>
