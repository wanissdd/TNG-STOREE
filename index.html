<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TNG STORE | Premium Streetwear</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600&family=Oswald:wght@700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        :root { --heading-font: 'Oswald', sans-serif; --body-font: 'Inter', sans-serif; }
        body { font-family: var(--body-font); background-color: #2b2b2b; color: white; margin: 0; overflow-x: hidden; }
        h1, h2, h3, .sidebar-link { font-family: var(--heading-font); text-transform: uppercase; letter-spacing: 1px; }

        /* Sidebar & Overlay */
        #sidebar { position: fixed; top: 0; left: -100%; width: 280px; height: 100%; background: #1a1a1a; z-index: 1000; transition: 0.4s ease; padding: 30px 20px; border-right: 1px solid #444; }
        #sidebar.open { left: 0; }
        .overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.6); display: none; z-index: 900; backdrop-filter: blur(4px); }

        /* Glassmorphism Panels */
        #myOrdersPanel {
            position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%) scale(0.9);
            width: 95%; max-width: 400px; background: rgba(255, 255, 255, 0.08); border-radius: 24px; 
            z-index: 1100; display: none; opacity: 0; transition: 0.3s; padding: 25px; 
            border: 1px solid rgba(255, 255, 255, 0.1); backdrop-filter: blur(20px);
        }
        #myOrdersPanel.active { transform: translate(-50%, -50%) scale(1); opacity: 1; display: block; }

        /* Order Card & Inputs */
        .order-card { background: white; border-radius: 24px; padding: 30px; color: black; margin-top: 20px; box-shadow: 0 15px 35px rgba(0,0,0,0.4); }
        .input-box { border: 1px solid #eee; border-radius: 12px; margin-bottom: 12px; background: #fcfcfc; display: flex; align-items: center; }
        .input-box input, .input-box select { flex: 1; border: none; padding: 14px; background: transparent; outline: none; font-size: 14px; color: black; }
        .input-box i { padding: 0 15px; color: #aaa; border-right: 1px solid #eee; }

        /* Selection Elements */
        .color-dot { width: 35px; height: 35px; border-radius: 50%; cursor: pointer; border: 2px solid #555; transition: 0.3s; }
        .color-dot.active { border-color: white; transform: scale(1.1); box-shadow: 0 0 10px rgba(255,255,255,0.3); }
        .size-btn { border: 1px solid #555; padding: 10px 22px; border-radius: 12px; font-weight: 600; transition: 0.3s; }
        .size-btn.active { background: white; color: black; border-color: white; }

        /* Transparent Gallery Cards */
        .product-card { background: rgba(255, 255, 255, 0.03); border-radius: 20px; overflow: hidden; border: 1px solid rgba(255, 255, 255, 0.08); cursor: pointer; backdrop-filter: blur(8px); transition: 0.3s; }
        .product-card:hover { transform: translateY(-5px); background: rgba(255, 255, 255, 0.07); }
        .product-card img { width: 100%; height: 200px; object-fit: cover; }

        .submit-btn { background: black; color: white; width: 100%; padding: 18px; border-radius: 35px; font-weight: 700; font-family: var(--heading-font); letter-spacing: 1px; margin-top: 10px; display: flex; justify-content: center; align-items: center; gap: 10px; }
    </style>
</head>

<body>

<div class="overlay" id="overlay" onclick="closeAllPanels()"></div>

<div id="sidebar">
    <div class="flex justify-between items-center mb-12">
        <span class="text-2xl font-bold italic tracking-tighter">TNG MENU</span>
        <i class="fa-solid fa-xmark text-2xl cursor-pointer" onclick="toggleSidebar()"></i>
    </div>
    <div class="space-y-8">
        <div class="sidebar-link cursor-pointer text-lg hover:text-gray-400 transition" onclick="filterItems('all')">All Collections</div>
        <div class="sidebar-link cursor-pointer text-lg hover:text-gray-400 transition" onclick="filterItems('أطقم')">Ensembles</div>
        <div class="sidebar-link cursor-pointer text-lg hover:text-gray-400 transition" onclick="filterItems('هوديز')">Hoodies</div>
        <div class="sidebar-link cursor-pointer text-lg hover:text-gray-400 transition" onclick="filterItems('تيشرتات')">T-Shirts</div>
    </div>
</div>

<header class="flex justify-between items-center p-5 sticky top-0 bg-[#2b2b2b]/80 backdrop-blur-md z-[500] border-b border-white/5">
    <i class="fa-solid fa-bars-staggered text-2xl cursor-pointer" onclick="toggleSidebar()"></i>
    <h1 class="text-2xl font-bold tracking-tighter">TNG STORE</h1>
    <div class="relative cursor-pointer" onclick="toggleOrdersPanel()">
        <i class="fa-solid fa-bag-shopping text-2xl"></i>
        <span id="badgeCount" class="absolute -top-1 -right-1 bg-white text-black text-[10px] font-bold w-4 h-4 rounded-full flex items-center justify-center hidden">0</span>
    </div>
</header>

<main class="max-w-md mx-auto p-4">
    
    <div id="myOrdersPanel">
        <div class="flex justify-between items-center mb-6">
            <h3 class="text-xl">My Bag</h3>
            <i class="fa-solid fa-xmark cursor-pointer" onclick="toggleOrdersPanel()"></i>
        </div>
        <div id="ordersList" class="space-y-4">
            <p class="text-gray-400 text-center italic">Your bag is empty.</p>
        </div>
    </div>

    <div id="productDisplay">
        <div class="relative">
            <img id="mainImg" class="w-full h-[480px] object-cover rounded-[35px] shadow-2xl mb-8 border border-white/5">
            <div class="absolute bottom-10 right-6 flex flex-col gap-4">
                <div class="color-dot active bg-black" onclick="changeColor('black', this)"></div>
                <div class="color-dot bg-gray-500" onclick="changeColor('gray', this)"></div>
            </div>
        </div>

        <h2 id="pTitle" class="text-4xl font-bold mb-2"></h2>
        <div id="pPrice" class="text-2xl font-light text-gray-300 mb-10"></div>

        <div class="mb-12">
            <p class="text-[10px] font-bold uppercase tracking-[0.2em] text-gray-500 mb-5">Select Size</p>
            <div class="flex gap-3">
                <button class="size-btn active" onclick="changeSize('S', this)">S</button>
                <button class="size-btn" onclick="changeSize('M', this)">M</button>
                <button class="size-btn" onclick="changeSize('L', this)">L</button>
                <button class="size-btn" onclick="changeSize('XL', this)">XL</button>
            </div>
        </div>

        <div class="order-card">
            <h3 class="text-center text-2xl mb-8 font-bold">Shipping Info</h3>
            <div class="input-box"><i class="fa-solid fa-user px-3 text-gray-400"></i><input type="text" id="nameInp" placeholder="Full Name"></div>
            <div class="input-box"><i class="fa-solid fa-phone px-3 text-gray-400"></i><input type="tel" id="phoneInp" placeholder="Phone Number"></div>
            <div class="input-box">
                <select id="wilayaInp"></select>
            </div>
            <div class="input-box"><i class="fa-solid fa-map px-3 text-gray-400"></i><input type="text" id="communeInp" placeholder="City / Commune"></div>

            <div class="my-8 text-xs font-semibold">
                <label class="flex justify-between p-4 border rounded-xl mb-3 cursor-pointer bg-gray-50">
                    <span>Pickup Office (600 DA)</span><input type="radio" name="deliv" value="Office" checked class="accent-black">
                </label>
                <label class="flex justify-between p-4 border rounded-xl cursor-pointer bg-gray-50">
                    <span>Home Delivery ( DA)</span><input type="radio" name="deliv" value="Home" class="accent-black">
                </label>
            </div>

            <button onclick="confirmOrder()" class="submit-btn">
                <span>Place Order</span>
                <i class="fa-solid fa-arrow-right"></i>
            </button>
        </div>
    </div>

    <div id="gallerySection" class="mt-20">
        <h3 class="text-[11px] font-bold uppercase tracking-[0.4em] text-gray-500 mb-10 border-b border-white/5 pb-5">Recommended Styles</h3>
        <div id="productsGrid" class="grid grid-cols-2 gap-5"></div>
    </div>
</main>

<script>
const token = "8356805368:AAEy8AILHp8lODLxPeS-Gp6dxUQduoWrtVc";
const chat_id = "8293116710";

const products = [
    { id: 4, name: "Vast Hoodie (توصيل باطل 40DA)", category: "أطقم", price: "4200 DA", imgs: { gray: "https://i.postimg.cc/KYryjMWw/IMG_20260210_225601_843.jpg", black: "https://i.postimg.cc/PqzkJw70/IMG_20260210_225603_585.jpg" } },
    { id: 0, name: "Baggy Joggers", category: "أطقم", price: "2000 DA", imgs: { gray: "https://i.postimg.cc/tggsN9Hx/IMG_20260210_223006_028.jpg", black: "https://i.postimg.cc/Gpp4xb1h/IMG_20260210_223009_331.jpg" } },
    { id: 1, name: "Street T-shirt", category: "تيشرتات", price: "2400 DA", imgs: { gray: "https://i.postimg.cc/kGTGLZCL/IMG_20260210_222158_000.jpg", black: "https://i.postimg.cc/T1t1BSG8/IMG_20260210_222155_392.jpg" } },
    { id: 2, name: "Essential Sweat", category: "هوديز", price: "2200 DA", imgs: { gray: "https://i.postimg.cc/L889rvQc/IMG_20260210_224341_709.jpg", black: "https://i.postimg.cc/3xx8P9fc/IMG_20260210_224344_638.jpg" } },
    { id: 3, name: "Classic Ensemble", category: "أطقم", price: "4200 DA", imgs: { gray: "https://i.postimg.cc/Qdd8RSnr/IMG_20260210_224348_639.jpg", black: "https://i.postimg.cc/mggL0Vp0/IMG_20260210_224350_951.jpg" } }
];

const wilayas = [
    "01 Adrar", "02 Chlef", "03 Laghouat", "04 Oum El Bouaghi", "05 Batna", "06 Bejaia", "07 Biskra", "08 Bechar", "09 Blida", "10 Bouira", 
    "11 Tamanrasset", "12 Tebessa", "13 Tlemcen", "14 Tiaret", "15 Tizi Ouzou", "16 Algiers", "17 Djelfa", "18 Jijel", "19 Setif", "20 Saida", 
    "21 Skikda", "22 Sidi Bel Abbes", "23 Annaba", "24 Guelma", "25 Constantine", "26 Medea", "27 Mostaganem", "28 M'Sila", "29 Mascara", "30 Ouargla", 
    "31 Oran", "32 El Bayadh", "33 Illizi", "34 Bordj Bou Arreridj", "35 Boumerdes", "36 El Tarf", "37 Tindouf", "38 Tissemsilt", "39 El Oued", "40 Khenchela", 
    "41 Souk Ahras", "42 Tipaza", "43 Mila", "44 Ain Defla", "45 Naama", "46 Ain Temouchent", "47 Ghardaia", "48 Relizane", "49 Timimoun", "50 Bordj Badji Mokhtar", 
    "51 Ouled Djellal", "52 Beni Abbes", "53 In Salah", "54 In Guezzam", "55 Touggourt", "56 Djanet", "57 El M'Ghair", "58 El Meniaa"
];

let curIdx = 0, sz = "S", clr = "black", orders = [];

function toggleSidebar() {
    const sb = document.getElementById("sidebar");
    const ov = document.getElementById("overlay");
    sb.classList.toggle("open");
    ov.style.display = (sb.classList.contains("open")) ? "block" : "none";
}

function toggleOrdersPanel() {
    const p = document.getElementById("myOrdersPanel");
    const ov = document.getElementById("overlay");
    p.classList.toggle("active");
    ov.style.display = (p.classList.contains("active")) ? "block" : "none";
}

function closeAllPanels() {
    document.getElementById("sidebar").classList.remove("open");
    document.getElementById("myOrdersPanel").classList.remove("active");
    document.getElementById("overlay").style.display = "none";
}

function loadProduct(id) {
    curIdx = products.findIndex(p => p.id === id);
    const p = products[curIdx];
    document.getElementById("pTitle").innerText = p.name;
    document.getElementById("pPrice").innerText = p.price;
    document.getElementById("mainImg").src = p.imgs[clr];
    window.scrollTo({top: 0, behavior: 'smooth'});
    closeAllPanels();
}

function changeColor(c, el) {
    clr = c;
    document.querySelectorAll(".color-dot").forEach(d => d.classList.remove("active"));
    el.classList.add("active");
    document.getElementById("mainImg").src = products[curIdx].imgs[c];
}

function changeSize(s, el) {
    sz = s;
    document.querySelectorAll(".size-btn").forEach(b => b.classList.remove("active"));
    el.classList.add("active");
}

function filterItems(cat) {
    const grid = document.getElementById("productsGrid");
    grid.innerHTML = "";
    const filtered = (cat === 'all') ? products : products.filter(p => p.category === cat);
    filtered.forEach(p => {
        grid.innerHTML += `
            <div class="product-card" onclick="loadProduct(${p.id})">
                <img src="${p.imgs.black}">
                <div class="p-4 text-center">
                    <p class="font-bold text-xs uppercase tracking-tighter">${p.name}</p>
                    <p class="text-[10px] text-gray-500 mt-1">${p.price}</p>
                </div>
            </div>`;
    });
}

function confirmOrder() {
    const n = document.getElementById("nameInp").value, ph = document.getElementById("phoneInp").value, w = document.getElementById("wilayaInp").value, c = document.getElementById("communeInp").value;
    const deliveryType = document.querySelector('input[name="deliv"]:checked').value;

    if(!n || !ph || !w || !c) return alert("Please fill all details!");

    const p = products[curIdx];
    orders.push({ name: p.name, price: p.price, sz: sz });
    
    const bc = document.getElementById("badgeCount");
    bc.innerText = orders.length; bc.classList.remove("hidden");
    
    document.getElementById("ordersList").innerHTML = orders.map(o => `
        <div class="p-4 bg-white/5 rounded-2xl border border-white/5 flex justify-between items-center text-xs">
            <span>${o.name} (${o.sz})</span><span class="font-bold">${o.price}</span>
        </div>
    `).join('');

    const msg = `🚀 *NEW ORDER ALERT!*\n\n` +
                `📦 *Product:* ${p.name}\n` +
                `📏 *Size:* ${sz} | 🎨 *Color:* ${clr}\n` +
                `--------------------------\n` +
                `👤 *Name:* ${n}\n` +
                `📞 *Phone:* ${ph}\n` +
                `📍 *Loc:* ${w}, ${c}\n` +
                `🚚 *Delivery:* ${deliveryType === 'Home' ? '🏠 Home Delivery' : '📦 Office Pickup'}`;

    fetch(`https://api.telegram.org/bot${token}/sendMessage?chat_id=${chat_id}&text=${encodeURIComponent(msg)}&parse_mode=Markdown`);
    alert("Order Successful! Delivery: " + deliveryType);
}

window.onload = () => {
    const sel = document.getElementById("wilayaInp");
    sel.innerHTML = '<option value="" disabled selected>Select Wilaya</option>';
    wilayas.forEach(w => sel.innerHTML += `<option value="${w}">${w}</option>`);
    loadProduct(4); filterItems('all');
}
</script>
</body>
</html>
