<style>
/* FAB floating button */
#whatsappFab {
  position: fixed;
  right: 20px;
  top: 50%;
  transform: translateY(-50%);
  background-color: #25D366;
  border-radius: 50%;
  width: 60px;
  height: 60px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.2);
  cursor: pointer;
  z-index: 9999;
  display: flex;
  justify-content: center;
  align-items: center;
}
#whatsappFab img {
  width: 35px;
  height: 35px;
}

/* Chat panel */
#whatsappPanel {
  position: fixed;
  right: 90px;
  top: 50%;
  transform: translateY(-50%);
  width: 300px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.2);
  z-index: 9998;
  display: none;
  flex-direction: column;
  font-family: Arial, sans-serif;
  overflow: hidden;
}

/* Header */
#whatsappPanelHeader {
  background-color: #25D366;
  color: white;
  padding: 10px;
  font-weight: bold;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
#whatsappPanelHeader span {
  cursor: pointer;
  font-size: 18px;
}

/* Products */
.whatsappProduct {
  display: flex;
  padding: 8px;
  border-bottom: 1px solid #f0f0f0;
}
.whatsappProduct img {
  width: 50px;
  height: 50px;
  border-radius: 6px;
  object-fit: cover;
}
.whatsappProduct div {
  margin-left: 10px;
  font-size: 14px;
}
.whatsappProduct h4 {
  margin: 0;
  font-size: 14px;
}
.whatsappProduct p {
  margin: 3px 0;
  font-size: 12px;
  color: #555;
}

/* Message box */
#whatsappMessage {
  border: none;
  padding: 8px;
  width: calc(100% - 16px);
  margin: 5px 8px;
  resize: none;
  font-size: 14px;
  border-radius: 6px;
  background: #f5f5f5;
}

/* Send button */
#whatsappSend {
  background: #25D366;
  color: white;
  padding: 8px;
  margin: 5px 8px 10px 8px;
  text-align: center;
  border-radius: 6px;
  cursor: pointer;
}
</style>

<div id="whatsappFab">
  <img src="https://upload.wikimedia.org/wikipedia/commons/6/6b/WhatsApp.svg" alt="WhatsApp">
</div>

<div id="whatsappPanel">
  <div id="whatsappPanelHeader">
    WhatsApp Catalog
    <span id="closePanel">&times;</span>
  </div>

  <div id="productList"></div>

  <textarea id="whatsappMessage" placeholder="Type your message..."></textarea>
  <div id="whatsappSend">Send on WhatsApp</div>
</div>

<script>
(function(){
  const WHATSAPP_NUMBER = "233549757544";
  const PRODUCTS = [
    {
      title: "Classic Leather Handbag",
      price: "₵250",
      img: "https://via.placeholder.com/160x160/E1A87B/000?text=Handbag",
      desc: "Premium leather tote for work, travel & everyday style.",
      link: "https://wa.me/p/8796681600402535/233549757544"
    },
    {
      title: "Wireless Bluetooth Headphones",
      price: "₵320",
      img: "https://via.placeholder.com/160x160/1A1A1A/FFF?text=Headphones",
      desc: "Deep bass, noise-cancelling & all-day comfort.",
      link: "https://wa.me/p/4801727346588745/233549757544"
    },
    {
      title: "Casual Sneakers",
      price: "₵180",
      img: "https://via.placeholder.com/160x160/C8E6C9/222?text=Sneakers",
      desc: "Lightweight sneakers perfect for daily wear.",
      link: "https://wa.me/p/5908362889193112/233549757544"
    },
    {
      title: "Luxury Wristwatch",
      price: "₵500",
      img: "https://via.placeholder.com/160x160/2E3B55/FFF?text=Watch",
      desc: "Elegant design with precision quartz movement.",
      link: "https://wa.me/p/5176804599022575/233549757544"
    }
  ];

  const productList = document.getElementById("productList");
  PRODUCTS.forEach(p => {
    const div = document.createElement("div");
    div.className = "whatsappProduct";
    div.innerHTML = `
      <img src="${p.img}" alt="${p.title}">
      <div>
        <h4>${p.title} - ${p.price}</h4>
        <p>${p.desc}</p>
      </div>
    `;
    div.onclick = () => {
      document.getElementById("whatsappMessage").value = `Hi, I'm interested in ${p.title} (${p.price}).`;
    };
    productList.appendChild(div);
  });

  // Toggle panel
  document.getElementById("whatsappFab").onclick = () => {
    document.getElementById("whatsappPanel").style.display = "flex";
  };
  document.getElementById("closePanel").onclick = () => {
    document.getElementById("whatsappPanel").style.display = "none";
  };

  // Send message
  document.getElementById("whatsappSend").onclick = () => {
    let message = encodeURIComponent(document.getElementById("whatsappMessage").value.trim());
    if(message){
      window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${message}`, "_blank");
    } else {
      alert("Please type a message first.");
    }
  };
})();
</script>




<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Debeatzgh - Hub & Projects</title>

    <!-- Tailwind CSS for modern styling -->

    <script src="https://cdn.tailwindcss.com"></script>

    <!-- FontAwesome for professional icons -->

    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <!-- EmailJS SDK -->

    <script type="text/javascript" src="https://cdn.jsdelivr.net/npm/@emailjs/browser@4/dist/email.min.js"></script>

    <script type="text/javascript">

        (function() {

            // Initialize EmailJS with your public key if needed, or leave ready for service integration

            emailjs.init("YOUR_PUBLIC_KEY");

        })();

    </script>

    <style>

        @keyframes scroll {
            0% { transform: translateX(0); }

            100% { transform: translateX(-50%); }

        }

        .animate-carousel {

            display: flex;

            width: max-content;

            animation: scroll 30s linear infinite;

        }

        .animate-carousel:hover {

            animation-play-state: paused;

        }

    </style>

</head>

<body class="bg-slate-900 text-slate-100 font-sans antialiased selection:bg-cyan-500 selection:text-white">

    <!-- Header / Navigation -->

    <header class="sticky top-0 z-50 bg-slate-900/80 backdrop-blur-md border-b border-slate-800">

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">

            <div class="flex items-center space-x-3">

                <div class="bg-gradient-to-tr from-cyan-500 to-blue-600 p-2 rounded-xl text-white">

                    <i class="fa-solid fa-code text-lg"></i>

                </div>

                <span class="font-bold text-lg tracking-wider text-white">Debeatzgh Hub</span>

            </div>

            <div class="flex items-center space-x-4">

                <a href="https://github.com/debeatzgh1/Debeatzgh-Collaborators-Hub/discussions/15" target="_blank" class="text-sm bg-slate-800 hover:bg-slate-700 px-4 py-2 rounded-lg border border-slate-700 transition flex items-center space-x-2">

                    <i class="fa-brands fa-github"></i>

                    <span>GitHub Discussion</span>

                </a>

            </div>

        </div>

    </header>

    <!-- SECTION 1: Splash Links Section -->

    <section class="py-16 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto text-center">

        <div class="mb-12">

            <h1 class="text-4xl sm:text-5xl font-extrabold text-white tracking-tight mb-4">

                Welcome to My <span class="text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 to-blue-500">Digital Ecosystem</span>

            </h1>

            <p class="text-slate-400 max-w-2xl mx-auto text-lg">

                Explore a curated splash collection of applications, starter kits, and developer tools. Click any link to open in a new overlay tab.

            </p>

        </div>

        <!-- Splash Link Grid -->

        <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-6 gap-4">

            <a href="https://debeatzgh1.github.io/1/" target="_blank" rel="noopener noreferrer" class="group bg-slate-800/50 hover:bg-slate-800 border border-slate-700/60 hover:border-cyan-500/50 p-4 rounded-xl flex flex-col items-center justify-center transition shadow-lg hover:shadow-cyan-500/10">

                <i class="fa-solid fa-globe text-2xl text-cyan-400 mb-2 group-hover:scale-110 transition-transform"></i>

                <span class="text-xs font-medium text-slate-300 truncate w-full">Project 1</span>

            </a>

            <a href="https://debeatzgh1.github.io/ai-chat/" target="_blank" rel="noopener noreferrer" class="group bg-slate-800/50 hover:bg-slate-800 border border-slate-700/60 hover:border-cyan-500/50 p-4 rounded-xl flex flex-col items-center justify-center transition shadow-lg hover:shadow-cyan-500/10">

                <i class="fa-solid fa-comments text-2xl text-cyan-400 mb-2 group-hover:scale-110 transition-transform"></i>

                <span class="text-xs font-medium text-slate-300 truncate w-full">AI Chat</span>

            </a>

            <a href="https://debeatzgh1.github.io/posts/" target="_blank" rel="noopener noreferrer" class="group bg-slate-800/50 hover:bg-slate-800 border border-slate-700/60 hover:border-cyan-500/50 p-4 rounded-xl flex flex-col items-center justify-center transition shadow-lg hover:shadow-cyan-500/10">

                <i class="fa-solid fa-newspaper text-2xl text-cyan-400 mb-2 group-hover:scale-110 transition-transform"></i>

                <span class="text-xs font-medium text-slate-300 truncate w-full">Posts</span>

            </a>

            <a href="https://debeatzgh1.github.io/Personal-Portfolio-site-/" target="_blank" rel="noopener noreferrer" class="group bg-slate-800/50 hover:bg-slate-800 border border-slate-700/60 hover:border-cyan-500/50 p-4 rounded-xl flex flex-col items-center justify-center transition shadow-lg hover:shadow-cyan-500/10">

                <i class="fa-solid fa-user-tie text-2xl text-cyan-400 mb-2 group-hover:scale-110 transition-transform"></i>

                <span class="text-xs font-medium text-slate-300 truncate w-full">Portfolio</span>

            </a>

            <a href="https://debeatzgh1.github.io/Debeatzgh-Collaborators-Hub/" target="_blank" rel="noopener noreferrer" class="group bg-slate-800/50 hover:bg-slate-800 border border-slate-700/60 hover:border-cyan-500/50 p-4 rounded-xl flex flex-col items-center justify-center transition shadow-lg hover:shadow-cyan-500/10">

                <i class="fa-solid fa-users text-2xl text-cyan-400 mb-2 group-hover:scale-110 transition-transform"></i>

                <span class="text-xs font-medium text-slate-300 truncate w-full">Collab Hub</span>

            </a>

            <a href="https://debeatzgh1.github.io/Decode-AI-starter-kit-/" target="_blank" rel="noopener noreferrer" class="group bg-slate-800/50 hover:bg-slate-800 border border-slate-700/60 hover:border-cyan-500/50 p-4 rounded-xl flex flex-col items-center justify-center transition shadow-lg hover:shadow-cyan-500/10">

                <i class="fa-solid fa-brain text-2xl text-cyan-400 mb-2 group-hover:scale-110 transition-transform"></i>

                <span class="text-xs font-medium text-slate-300 truncate w-full">Decode AI</span>

            </a>

            <a href="https://debeatzgh1.github.io/The-Ultimate-Guide-to-Side-Hustle/" target="_blank" rel="noopener noreferrer" class="group bg-slate-800/50 hover:bg-slate-800 border border-slate-700/60 hover:border-cyan-500/50 p-4 rounded-xl flex flex-col items-center justify-center transition shadow-lg hover:shadow-cyan-500/10">

                <i class="fa-solid fa-rocket text-2xl text-cyan-400 mb-2 group-hover:scale-110 transition-transform"></i>

                <span class="text-xs font-medium text-slate-300 truncate w-full">Side Hustle</span>

            </a>

            <a href="https://debeatzgh1.github.io/firebase-front-end-components/" target="_blank" rel="noopener noreferrer" class="group bg-slate-800/50 hover:bg-slate-800 border border-slate-700/60 hover:border-cyan-500/50 p-4 rounded-xl flex flex-col items-center justify-center transition shadow-lg hover:shadow-cyan-500/10">

                <i class="fa-solid fa-fire text-2xl text-cyan-400 mb-2 group-hover:scale-110 transition-transform"></i>

                <span class="text-xs font-medium text-slate-300 truncate w-full">Firebase UI</span>

            </a>

            <a href="https://debeatzgh1.github.io/sales/" target="_blank" rel="noopener noreferrer" class="group bg-slate-800/50 hover:bg-slate-800 border border-slate-700/60 hover:border-cyan-500/50 p-4 rounded-xl flex flex-col items-center justify-center transition shadow-lg hover:shadow-cyan-500/10">

                <i class="fa-solid fa-chart-line text-2xl text-cyan-400 mb-2 group-hover:scale-110 transition-transform"></i>

                <span class="text-xs font-medium text-slate-300 truncate w-full">Sales</span>

            </a>

            <a href="https://debeatzgh1.github.io/me-/" target="_blank" rel="noopener noreferrer" class="group bg-slate-800/50 hover:bg-slate-800 border border-slate-700/60 hover:border-cyan-500/50 p-4 rounded-xl flex flex-col items-center justify-center transition shadow-lg hover:shadow-cyan-500/10">

                <i class="fa-solid fa-id-badge text-2xl text-cyan-400 mb-2 group-hover:scale-110 transition-transform"></i>

                <span class="text-xs font-medium text-slate-300 truncate w-full">About Me</span>

            </a>

            <a href="https://debeatzgh1.github.io/debeatzgh/" target="_blank" rel="noopener noreferrer" class="group bg-slate-800/50 hover:bg-slate-800 border border-slate-700/60 hover:border-cyan-500/50 p-4 rounded-xl flex flex-col items-center justify-center transition shadow-lg hover:shadow-cyan-500/10">

                <i class="fa-solid fa-house text-2xl text-cyan-400 mb-2 group-hover:scale-110 transition-transform"></i>

                <span class="text-xs font-medium text-slate-300 truncate w-full">Debeatzgh</span>

            </a>

            <a href="https://debeatzgh1.github.io/Side-hustle-starter-kit-/" target="_blank" rel="noopener noreferrer" class="group bg-slate-800/50 hover:bg-slate-800 border border-slate-700/60 hover:border-cyan-500/50 p-4 rounded-xl flex flex-col items-center justify-center transition shadow-lg hover:shadow-cyan-500/10">

                <i class="fa-solid fa-box-open text-2xl text-cyan-400 mb-2 group-hover:scale-110 transition-transform"></i>

                <span class="text-xs font-medium text-slate-300 truncate w-full">Hustle Kit</span>

            </a>

            <a href="https://debeatzgh1.github.io/Online-business-kit/" target="_blank" rel="noopener noreferrer" class="group bg-slate-800/50 hover:bg-slate-800 border border-slate-700/60 hover:border-cyan-500/50 p-4 rounded-xl flex flex-col items-center justify-center transition shadow-lg hover:shadow-cyan-500/10">

                <i class="fa-solid fa-briefcase text-2xl text-cyan-400 mb-2 group-hover:scale-110 transition-transform"></i>

                <span class="text-xs font-medium text-slate-300 truncate w-full">Business Kit</span>

            </a>

            <a href="https://debeatzgh1.github.io/Modern-homepage-styling-with-TailwindCSS-/" target="_blank" rel="noopener noreferrer" class="group bg-slate-800/50 hover:bg-slate-800 border border-slate-700/60 hover:border-cyan-500/50 p-4 rounded-xl flex flex-col items-center justify-center transition shadow-lg hover:shadow-cyan-500/10">

                <i class="fa-solid fa-wand-magic-sparkles text-2xl text-cyan-400 mb-2 group-hover:scale-110 transition-transform"></i>

                <span class="text-xs font-medium text-slate-300 truncate w-full">Tailwind CSS</span>

            </a>

            <a href="https://debeatzgh1.github.io/menu-widget-/" target="_blank" rel="noopener noreferrer" class="group bg-slate-800/50 hover:bg-slate-800 border border-slate-700/60 hover:border-cyan-500/50 p-4 rounded-xl flex flex-col items-center justify-center transition shadow-lg hover:shadow-cyan-500/10">

                <i class="fa-solid fa-bars text-2xl text-cyan-400 mb-2 group-hover:scale-110 transition-transform"></i>

                <span class="text-xs font-medium text-slate-300 truncate w-full">Menu Widget</span>

            </a>

            <a href="https://debeatzgh1.github.io/MB--online-/" target="_blank" rel="noopener noreferrer" class="group bg-slate-800/50 hover:bg-slate-800 border border-slate-700/60 hover:border-cyan-500/50 p-4 rounded-xl flex flex-col items-center justify-center transition shadow-lg hover:shadow-cyan-500/10">

                <i class="fa-solid fa-store text-2xl text-cyan-400 mb-2 group-hover:scale-110 transition-transform"></i>

                <span class="text-xs font-medium text-slate-300 truncate w-full">MB Online</span>

            </a>

            <a href="https://debeatzgh1.github.io/popup-html-page-generator-blogger/" target="_blank" rel="noopener noreferrer" class="group bg-slate-800/50 hover:bg-slate-800 border border-slate-700/60 hover:border-cyan-500/50 p-4 rounded-xl flex flex-col items-center justify-center transition shadow-lg hover:shadow-cyan-500/10">

                <i class="fa-solid fa-window-maximize text-2xl text-cyan-400 mb-2 group-hover:scale-110 transition-transform"></i>

                <span class="text-xs font-medium text-slate-300 truncate w-full">Popup Gen</span>

            </a>

            <a href="https://debeatzgh1.github.io/-Floating-Dock-Smart-Iframe-Modal/#" target="_blank" rel="noopener noreferrer" class="group bg-slate-800/50 hover:bg-slate-800 border border-slate-700/60 hover:border-cyan-500/50 p-4 rounded-xl flex flex-col items-center justify-center transition shadow-lg hover:shadow-cyan-500/10">

                <i class="fa-solid fa-layer-group text-2xl text-cyan-400 mb-2 group-hover:scale-110 transition-transform"></i>

                <span class="text-xs font-medium text-slate-300 truncate w-full">Floating Dock</span>

            </a>

            <a href="https://debeatzgh1.github.io/Homepage-floating-button-with-tailwind-css-/#central-link-hub" target="_blank" rel="noopener noreferrer" class="group bg-slate-800/50 hover:bg-slate-800 border border-slate-700/60 hover:border-cyan-500/50 p-4 rounded-xl flex flex-col items-center justify-center transition shadow-lg hover:shadow-cyan-500/10">

                <i class="fa-solid fa-circle-dot text-2xl text-cyan-400 mb-2 group-hover:scale-110 transition-transform"></i>

                <span class="text-xs font-medium text-slate-300 truncate w-full">Floating Btn</span>

            </a>

        </div>

    </section>

    <!-- SECTION 2: Auto-Scroll Carousel Section (oEmbed Cards) -->

    <section class="py-16 bg-slate-950/50 border-y border-slate-800 overflow-hidden">

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mb-8">

            <h2 class="text-2xl sm:text-3xl font-bold text-white tracking-tight flex items-center space-x-3">

                <i class="fa-solid fa-rotate text-cyan-400"></i>

                <span>Interactive Live Showcase Carousel</span>

            </h2>

            <p class="text-slate-400 text-sm mt-1">Auto-scrolling preview cards linking to professional GitHub Pages.</p>

        </div>

        <div class="relative w-full overflow-hidden">

            <div class="animate-carousel flex space-x-6 py-4">

                <div class="w-80 bg-slate-800 border border-slate-700 rounded-xl p-5 flex-shrink-0 flex flex-col justify-between shadow-xl">

                    <div>

                        <div class="flex items-center justify-between mb-3">

                            <span class="text-xs font-semibold px-2.5 py-1 rounded-full bg-cyan-500/10 text-cyan-400 border border-cyan-500/20">oEmbed Preview</span>

                            <i class="fa-brands fa-github text-slate-400 text-lg"></i>

                        </div>

                        <h3 class="font-bold text-white text-lg mb-2">AI Chat Integration</h3>

                        <p class="text-slate-400 text-xs mb-4">Advanced interface built for seamless real-time AI conversations and interactions.</p>

                    </div>

                    <a href="https://debeatzgh1.github.io/ai-chat/" target="_blank" class="w-full bg-cyan-600 hover:bg-cyan-500 text-white text-xs font-semibold py-2 px-4 rounded-lg text-center transition flex items-center justify-center space-x-2">

                        <span>Launch App</span>

                        <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>

                    </a>

                </div>

                <div class="w-80 bg-slate-800 border border-slate-700 rounded-xl p-5 flex-shrink-0 flex flex-col justify-between shadow-xl">

                    <div>

                        <div class="flex items-center justify-between mb-3">

                            <span class="text-xs font-semibold px-2.5 py-1 rounded-full bg-cyan-500/10 text-cyan-400 border border-cyan-500/20">oEmbed Preview</span>

                            <i class="fa-brands fa-github text-slate-400 text-lg"></i>

                        </div>

                        <h3 class="font-bold text-white text-lg mb-2">Personal Portfolio</h3>

                        <p class="text-slate-400 text-xs mb-4">Professional showcase highlighting developer experience, skills, and projects.</p>

                    </div>

                    <a href="https://debeatzgh1.github.io/Personal-Portfolio-site-/" target="_blank" class="w-full bg-cyan-600 hover:bg-cyan-500 text-white text-xs font-semibold py-2 px-4 rounded-lg text-center transition flex items-center justify-center space-x-2">

                        <span>Launch App</span>

                        <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>

                    </a>

                </div>

                <div class="w-80 bg-slate-800 border border-slate-700 rounded-xl p-5 flex-shrink-0 flex flex-col justify-between shadow-xl">

                    <div>

                        <div class="flex items-center justify-between mb-3">

                            <span class="text-xs font-semibold px-2.5 py-1 rounded-full bg-cyan-500/10 text-cyan-400 border border-cyan-500/20">oEmbed Preview</span>

                            <i class="fa-brands fa-github text-slate-400 text-lg"></i>

                        </div>

                        <h3 class="font-bold text-white text-lg mb-2">Collaborators Hub</h3>

                        <p class="text-slate-400 text-xs mb-4">Community hub designed for contributors to connect, share discussions, and build.</p>

                    </div>

                    <a href="https://debeatzgh1.github.io/Debeatzgh-Collaborators-Hub/" target="_blank" class="w-full bg-cyan-600 hover:bg-cyan-500 text-white text-xs font-semibold py-2 px-4 rounded-lg text-center transition flex items-center justify-center space-x-2">

                        <span>Launch App</span>

                        <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>

                    </a>

                </div>

                <div class="w-80 bg-slate-800 border border-slate-700 rounded-xl p-5 flex-shrink-0 flex flex-col justify-between shadow-xl">

                    <div>

                        <div class="flex items-center justify-between mb-3">

                            <span class="text-xs font-semibold px-2.5 py-1 rounded-full bg-cyan-500/10 text-cyan-400 border border-cyan-500/20">oEmbed Preview</span>

                            <i class="fa-brands fa-github text-slate-400 text-lg"></i>

                        </div>

                        <h3 class="font-bold text-white text-lg mb-2">Decode AI Starter Kit</h3>

                        <p class="text-slate-400 text-xs mb-4">Jumpstart your machine learning projects with clean setups and utility scripts.</p>

                    </div>

                    <a href="https://debeatzgh1.github.io/Decode-AI-starter-kit-/" target="_blank" class="w-full bg-cyan-600 hover:bg-cyan-500 text-white text-xs font-semibold py-2 px-4 rounded-lg text-center transition flex items-center justify-center space-x-2">

                        <span>Launch App</span>

                        <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>

                    </a>

                </div>

                <div class="w-80 bg-slate-800 border border-slate-700 rounded-xl p-5 flex-shrink-0 flex flex-col justify-between shadow-xl">

                    <div>

                        <div class="flex items-cent
