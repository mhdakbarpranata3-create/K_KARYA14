```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>K-Karya 1_4 | Galeri Seni Sekolah</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;600;700&family=Playfair+Display:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background-color: #fcfcfc;
        }
        h1, h2, h3, .serif {
            font-family: 'Playfair Display', serif;
        }
        .pastel-blue { background-color: #e3f2fd; }
        .pastel-pink { background-color: #fce4ec; }
        .pastel-green { background-color: #e8f5e9; }
        .pastel-yellow { background-color: #fff9c4; }
        
        .fade-in {
            animation: fadeIn 0.5s ease-in;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .product-card:hover img {
            transform: scale(1.05);
        }
        .active-nav {
            border-bottom: 2px solid #333;
        }
    </style>
</head>
<body class="text-gray-800">

    <!-- Navigasi -->
    <nav class="fixed w-full z-50 bg-white/80 backdrop-blur-md border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-6 py-4 flex justify-between items-center">
            <div class="text-2xl font-bold tracking-tighter text-gray-900 cursor-pointer" onclick="showPage('home')">
                K-KARYA<span class="text-pink-300">1_4</span>
            </div>
            <div class="hidden md:flex space-x-8 font-medium text-sm uppercase tracking-widest">
                <button onclick="showPage('home')" class="nav-link hover:text-pink-400 transition">Home</button>
                <button onclick="showPage('shop')" class="nav-link hover:text-pink-400 transition">Shop</button>
                <button onclick="showPage('about')" class="nav-link hover:text-pink-400 transition">About Us</button>
            </div>
            <div class="flex items-center space-x-5">
                <button onclick="showPage('cart')" class="relative p-2">
                    <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.5">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z" />
                    </svg>
                    <span id="cart-count" class="absolute top-0 right-0 bg-pink-300 text-white text-[10px] rounded-full h-4 w-4 flex items-center justify-center">0</span>
                </button>
                <button class="md:hidden">
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7" />
                    </svg>
                </button>
            </div>
        </div>
    </nav>

    <!-- Konten Utama -->
    <main class="pt-20">
        
        <!-- HALAMAN HOME -->
        <section id="page-home" class="page-content fade-in">
            <!-- Hero Section -->
            <div class="relative h-[85vh] flex items-center overflow-hidden">
                <div class="absolute inset-0 z-0">
                    <img src="https://images.unsplash.com/photo-1460661419201-fd4cecdf8a8b?auto=format&fit=crop&q=80&w=2000" alt="Hero Art" class="w-full h-full object-cover">
                    <div class="absolute inset-0 bg-black/20"></div>
                </div>
                <div class="relative z-10 max-w-7xl mx-auto px-6 text-white">
                    <h1 class="text-6xl md:text-8xl font-bold mb-4 leading-tight">Ekspresi Jiwa<br>Muda Siswa.</h1>
                    <p class="text-lg md:text-xl max-w-xl mb-8 font-light opacity-90">Koleksi kurasi karya seni terbaik dari siswa-siswi berbakat K-Karya 1_4. Dari kanvas ke hati Anda.</p>
                    <button onclick="showPage('shop')" class="bg-white text-gray-900 px-10 py-4 rounded-full font-semibold hover:bg-pink-100 transition shadow-xl uppercase text-xs tracking-widest">Jelajahi Karya</button>
                </div>
            </div>

            <!-- Featured Categories -->
            <div class="max-w-7xl mx-auto px-6 py-20">
                <div class="text-center mb-16">
                    <h2 class="text-4xl font-bold mb-2">Kategori Karya</h2>
                    <p class="text-gray-500">Temukan keindahan dalam berbagai bentuk</p>
                </div>
                <div class="grid grid-cols-1 md:grid-cols-4 gap-6">
                    <div class="pastel-blue p-8 rounded-3xl text-center group cursor-pointer transition hover:shadow-lg" onclick="showPage('shop', 'lukisan')">
                        <div class="mb-4 text-3xl">🎨</div>
                        <h3 class="text-xl font-bold mb-2">Lukisan Kanvas</h3>
                        <p class="text-sm text-gray-600">Goresan warna penuh makna.</p>
                    </div>
                    <div class="pastel-pink p-8 rounded-3xl text-center group cursor-pointer transition hover:shadow-lg" onclick="showPage('shop', 'buku')">
                        <div class="mb-4 text-3xl">📖</div>
                        <h3 class="text-xl font-bold mb-2">Buku Siswa</h3>
                        <p class="text-sm text-gray-600">Antologi literasi kreatif.</p>
                    </div>
                    <div class="pastel-green p-8 rounded-3xl text-center group cursor-pointer transition hover:shadow-lg" onclick="showPage('shop', 'digital')">
                        <div class="mb-4 text-3xl">💻</div>
                        <h3 class="text-xl font-bold mb-2">Sketsa Digital</h3>
                        <p class="text-sm text-gray-600">Seni modern masa depan.</p>
                    </div>
                    <div class="pastel-yellow p-8 rounded-3xl text-center group cursor-pointer transition hover:shadow-lg" onclick="showPage('shop', 'kerajinan')">
                        <div class="mb-4 text-3xl">🏺</div>
                        <h3 class="text-xl font-bold mb-2">Kerajinan</h3>
                        <p class="text-sm text-gray-600">Karya tangan fungsional.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- HALAMAN SHOP (GALERI) -->
        <section id="page-shop" class="page-content hidden fade-in py-12">
            <div class="max-w-7xl mx-auto px-6">
                <div class="flex flex-col md:flex-row justify-between items-end mb-12 gap-6">
                    <div>
                        <h2 class="text-5xl font-bold mb-2">Galeri Seni</h2>
                        <p class="text-gray-500">Mendukung bakat, mengapresiasi karya.</p>
                    </div>
                    <div class="flex space-x-4">
                        <button class="px-6 py-2 border border-gray-200 rounded-full text-sm hover:bg-gray-50">Filter</button>
                        <select class="px-6 py-2 border border-gray-200 rounded-full text-sm bg-white outline-none">
                            <option>Terbaru</option>
                            <option>Harga Rendah - Tinggi</option>
                            <option>Populer</option>
                        </select>
                    </div>
                </div>

                <div id="product-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-x-6 gap-y-12">
                    <!-- Produk akan dirender di sini via JS -->
                </div>
            </div>
        </section>

        <!-- HALAMAN DETAIL PRODUK -->
        <section id="page-product-detail" class="page-content hidden fade-in py-12">
            <div class="max-w-6xl mx-auto px-6">
                <button onclick="showPage('shop')" class="mb-8 flex items-center text-sm text-gray-500 hover:text-black">
                    <svg class="w-4 h-4 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path d="M15 19l-7-7 7-7"></path></svg>
                    Kembali ke Galeri
                </button>
                <div id="detail-content" class="grid grid-cols-1 md:grid-cols-2 gap-16">
                    <!-- Detail produk dirender di sini -->
                </div>
            </div>
        </section>

        <!-- HALAMAN ABOUT -->
        <section id="page-about" class="page-content hidden fade-in py-20 bg-gray-50">
            <div class="max-w-4xl mx-auto px-6 text-center">
                <h2 class="text-5xl font-bold mb-8 italic">Tentang K-Karya 1_4</h2>
                <div class="aspect-video mb-12 rounded-3xl overflow-hidden shadow-2xl">
                    <img src="https://images.unsplash.com/photo-1513364776144-60967b0f800f?auto=format&fit=crop&q=80&w=1200" alt="Studio Seni" class="w-full h-full object-cover">
                </div>
                <p class="text-xl leading-relaxed text-gray-600 mb-8">
                    K-Karya 1_4 adalah wadah kreativitas yang lahir dari semangat siswa untuk berekspresi. Kami percaya bahwa setiap goresan kuas dan setiap untaian kata memiliki kekuatan untuk mengubah perspektif.
                </p>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8 text-left mt-16">
                    <div>
                        <h4 class="font-bold text-lg mb-2">Visi Kami</h4>
                        <p class="text-sm text-gray-500">Menjadi pusat inovasi seni sekolah yang profesional dan berdampak sosial.</p>
                    </div>
                    <div>
                        <h4 class="font-bold text-lg mb-2">Misi</h4>
                        <p class="text-sm text-gray-500">Mengembangkan potensi kewirausahaan siswa melalui karya seni yang autentik.</p>
                    </div>
                    <div>
                        <h4 class="font-bold text-lg mb-2">Apresiasi</h4>
                        <p class="text-sm text-gray-500">Seluruh hasil penjualan dialokasikan untuk pengembangan studio seni siswa.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- HALAMAN CART -->
        <section id="page-cart" class="page-content hidden fade-in py-20">
            <div class="max-w-3xl mx-auto px-6">
                <h2 class="text-4xl font-bold mb-12">Keranjang Anda</h2>
                <div id="cart-items" class="space-y-8 border-t border-gray-100 pt-8">
                    <!-- Item keranjang dirender di sini -->
                </div>
                <div id="cart-empty" class="text-center py-20 hidden">
                    <p class="text-gray-400 mb-6 italic text-lg">Keranjang belanja Anda masih kosong.</p>
                    <button onclick="showPage('shop')" class="text-black underline font-bold">Mulai Belanja</button>
                </div>
                <div id="cart-footer" class="mt-12 pt-8 border-t border-gray-100 flex justify-between items-center">
                    <div>
                        <p class="text-gray-500 text-sm">Total Estimasi</p>
                        <h3 id="cart-total" class="text-2xl font-bold italic">Rp 0</h3>
                    </div>
                    <button onclick="alert('Checkout Berhasil! Terima kasih telah mendukung karya siswa.')" class="bg-black text-white px-12 py-4 rounded-full hover:bg-gray-800 transition">Bayar Sekarang</button>
                </div>
            </div>
        </section>

    </main>

    <footer class="bg-white border-t border-gray-100 py-16 mt-20">
        <div class="max-w-7xl mx-auto px-6 grid grid-cols-1 md:grid-cols-4 gap-12">
            <div class="col-span-2">
                <div class="text-2xl font-bold mb-6 italic">K-Karya 1_4</div>
                <p class="text-gray-400 max-w-sm">Wadah resmi karya seni dan literasi sekolah. Dukung terus seniman muda Indonesia.</p>
            </div>
            <div>
                <h4 class="font-bold mb-6 uppercase text-xs tracking-widest">Tautan Cepat</h4>
                <ul class="space-y-4 text-sm text-gray-500">
                    <li><a href="#" class="hover:text-black">Kebijakan Privasi</a></li>
                    <li><a href="#" class="hover:text-black">Pengiriman</a></li>
                    <li><a href="#" class="hover:text-black">Kontak Kami</a></li>
                </ul>
            </div>
            <div>
                <h4 class="font-bold mb-6 uppercase text-xs tracking-widest">Media Sosial</h4>
                <ul class="space-y-4 text-sm text-gray-500">
                    <li><a href="#" class="hover:text-black">Instagram</a></li>
                    <li><a href="#" class="hover:text-black">TikTok</a></li>
                    <li><a href="#" class="hover:text-black">YouTube</a></li>
                </ul>
            </div>
        </div>
        <div class="max-w-7xl mx-auto px-6 mt-16 pt-8 border-t border-gray-50 text-center text-xs text-gray-400">
            &copy; 2024 K-Karya 1_4. Est. in Class.
        </div>
    </footer>

    <script>
        // Data Produk Mockup
        const products = [
            {
                id: 1,
                name: "Senja di Perpustakaan",
                category: "lukisan",
                price: 250000,
                artist: "Alya Safira",
                desc: "Lukisan akrilik di atas kanvas 40x40cm. Terinspirasi dari suasana tenang perpustakaan sekolah saat sore hari.",
                img: "https://images.unsplash.com/photo-1549490349-8643362247b5?auto=format&fit=crop&q=80&w=800"
            },
            {
                id: 2,
                name: "Antologi Puisi: Jejak Kertas",
                category: "buku",
                price: 85000,
                artist: "Klub Literasi 1_4",
                desc: "Kumpulan 50 puisi pilihan karya siswa lintas angkatan. Hardcover dengan desain minimalis.",
                img: "https://images.unsplash.com/photo-1544947950-fa07a98d237f?auto=format&fit=crop&q=80&w=800"
            },
            {
                id: 3,
                name: "Cyberpunk Jakarta 2077",
                category: "digital",
                price: 120000,
                artist: "Bima Putra",
                desc: "Karya digital painting resolusi tinggi. Cocok untuk dekorasi kamar modern atau wallpaper PC.",
                img: "https://images.unsplash.com/photo-1563089145-599997674d42?auto=format&fit=crop&q=80&w=800"
            },
            {
                id: 4,
                name: "Pot Keramik Hand-Painted",
                category: "kerajinan",
                price: 150000,
                artist: "Dina Larasati",
                desc: "Pot tanah liat yang dilukis manual dengan motif floral pastel. Hanya tersedia 1 buah.",
                img: "https://images.unsplash.com/photo-1485955900006-10f4d324d411?auto=format&fit=crop&q=80&w=800"
            },
            {
                id: 5,
                name: "Mimpi Dalam Botol",
                category: "lukisan",
                price: 320000,
                artist: "Alya Safira",
                desc: "Lukisan surrealis yang menggambarkan imajinasi tanpa batas masa remaja.",
                img: "https://images.unsplash.com/photo-1541963463532-d68292c34b19?auto=format&fit=crop&q=80&w=800"
            },
            {
                id: 6,
                name: "Totebag Lukis Kanvas",
                category: "kerajinan",
                price: 65000,
                artist: "Siswa Kelas X-2",
                desc: "Totebag ramah lingkungan dengan lukisan tangan unik di setiap tasnya.",
                img: "https://images.unsplash.com/photo-1544816155-12df9643f363?auto=format&fit=crop&q=80&w=800"
            }
        ];

        let cart = [];

        // Fungsi Navigasi
        function showPage(pageId, filter = null) {
            document.querySelectorAll('.page-content').forEach(p => p.classList.add('hidden'));
            document.getElementById('page-' + pageId).classList.remove('hidden');
            window.scrollTo(0,0);

            if(pageId === 'shop') {
                renderProducts(filter);
            }
            if(pageId === 'cart') {
                renderCart();
            }
        }

        // Render Daftar Produk
        function renderProducts(filter) {
            const grid = document.getElementById('product-grid');
            const displayProducts = filter ? products.filter(p => p.category === filter) : products;
            
            grid.innerHTML = displayProducts.map(p => `
                <div class="product-card group cursor-pointer" onclick="showProductDetail(${p.id})">
                    <div class="aspect-[4/5] overflow-hidden rounded-2xl bg-gray-100 mb-4 transition">
                        <img src="${p.img}" alt="${p.name}" class="w-full h-full object-cover transition-transform duration-500">
                    </div>
                    <div class="flex justify-between items-start">
                        <div>
                            <p class="text-[10px] uppercase tracking-widest text-gray-400 mb-1">${p.category}</p>
                            <h3 class="font-bold text-lg group-hover:text-pink-400 transition">${p.name}</h3>
                            <p class="text-sm text-gray-500 italic">Oleh ${p.artist}</p>
                        </div>
                        <p class="font-semibold text-sm italic">Rp ${p.price.toLocaleString('id-ID')}</p>
                    </div>
                </div>
            `).join('');
        }

        // Render Detail Produk
        function showProductDetail(id) {
            const product = products.find(p => p.id === id);
            const container = document.getElementById('detail-content');
            
            showPage('product-detail');
            
            container.innerHTML = `
                <div class="rounded-3xl overflow-hidden shadow-2xl bg-gray-100 aspect-square">
                    <img src="${product.img}" alt="${product.name}" class="w-full h-full object-cover">
                </div>
                <div class="flex flex-col justify-center">
                    <p class="text-xs uppercase tracking-[0.3em] text-pink-400 font-bold mb-4">${product.category}</p>
                    <h2 class="text-5xl font-bold mb-2 italic">${product.name}</h2>
                    <p class="text-xl text-gray-600 italic mb-8">Karya ${product.artist}</p>
                    
                    <div class="h-px bg-gray-100 w-full mb-8"></div>
                    
                    <p class="text-gray-500 leading-relaxed mb-10">
                        ${product.desc}
                    </p>
                    
                    <div class="flex items-center justify-between mb-10">
                        <span class="text-3xl font-bold">Rp ${product.price.toLocaleString('id-ID')}</span>
                        <div class="flex space-x-2">
                            <span class="px-3 py-1 bg-green-50 text-green-600 text-xs rounded-full">Tersedia</span>
                        </div>
                    </div>
                    
                    <button onclick="addToCart(${product.id})" class="w-full bg-black text-white py-5 rounded-full font-bold hover:bg-gray-800 transition shadow-lg flex justify-center items-center">
                        <svg class="w-5 h-5 mr-3" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"></path></svg>
                        Tambahkan ke Keranjang
                    </button>
                    
                    <div class="mt-8 grid grid-cols-2 gap-4 text-[10px] text-gray-400 uppercase tracking-widest text-center">
                        <div class="border border-gray-100 p-4 rounded-xl italic">Sertifikat Autentikasi</div>
                        <div class="border border-gray-100 p-4 rounded-xl italic">Kemasan Aman</div>
                    </div>
                </div>
            `;
        }

        // Logika Keranjang
        function addToCart(id) {
            const product = products.find(p => p.id === id);
            cart.push(product);
            updateCartCount();
            
            const btn = event.currentTarget;
            const originalText = btn.innerHTML;
            btn.innerHTML = "Berhasil Ditambahkan!";
            btn.classList.replace('bg-black', 'bg-green-500');
            
            setTimeout(() => {
                btn.innerHTML = originalText;
                btn.classList.replace('bg-green-500', 'bg-black');
            }, 2000);
        }

        function updateCartCount() {
            document.getElementById('cart-count').innerText = cart.length;
        }

        function renderCart() {
            const container = document.getElementById('cart-items');
            const emptyMsg = document.getElementById('cart-empty');
            const footer = document.getElementById('cart-footer');
            const totalEl = document.getElementById('cart-total');

            if (cart.length === 0) {
                container.innerHTML = '';
                emptyMsg.classList.remove('hidden');
                footer.classList.add('hidden');
                return;
            }

            emptyMsg.classList.add('hidden');
            footer.classList.remove('hidden');

            let total = 0;
            container.innerHTML = cart.map((item, index) => {
                total += item.price;
                return `
                    <div class="flex items-center gap-6 group">
                        <div class="w-24 h-24 bg-gray-100 rounded-xl overflow-hidden flex-shrink-0">
                            <img src="${item.img}" class="w-full h-full object-cover">
                        </div>
                        <div class="flex-grow">
                            <h4 class="font-bold text-lg">${item.name}</h4>
                            <p class="text-sm text-gray-500 italic">${item.artist}</p>
                        </div>
                        <div class="text-right">
                            <p class="font-bold mb-2 italic text-sm">Rp ${item.price.toLocaleString('id-ID')}</p>
                            <button onclick="removeFromCart(${index})" class="text-xs text-red-400 hover:underline">Hapus</button>
                        </div>
                    </div>
                `;
            }).join('');

            totalEl.innerText = `Rp ${total.toLocaleString('id-ID')}`;
        }

        function removeFromCart(index) {
            cart.splice(index, 1);
            updateCartCount();
            renderCart();
        }

        // Inisialisasi
        window.onload = () => {
            renderProducts();
        }
    </script>
</body>
</html>

```
