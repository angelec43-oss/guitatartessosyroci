[guitatartessosyroci.index.html](https://github.com/user-attachments/files/24414771/guitatartessosyroci.index.html)
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Barrio de la Guita Tartessos y Rocío</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.5; } }
        .animate-pulse { animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite; }
    </style>
</head>
<body class="min-h-screen bg-gradient-to-br from-blue-50 via-white to-cyan-50">
    <header class="relative h-96 overflow-hidden">
        <div class="absolute inset-0">
            <svg class="w-full h-full" viewBox="0 0 800 400" preserveAspectRatio="xMidYMid slice">
                <defs>
                    <linearGradient id="sky" x1="0%" y1="0%" x2="0%" y2="100%">
                        <stop offset="0%" style="stop-color: #fef3c7" />
                        <stop offset="50%" style="stop-color: #fed7aa" />
                        <stop offset="100%" style="stop-color: #fca5a5" />
                    </linearGradient>
                </defs>
                <rect width="800" height="400" fill="url(#sky)" />
                <rect x="20" y="80" width="180" height="150" fill="#fbbf24" opacity="0.9"/>
                <rect x="40" y="100" width="40" height="50" fill="#92400e" opacity="0.7"/>
                <polygon points="600,80 780,80 780,200 600,200" fill="#78716c" opacity="0.8"/>
                <rect x="0" y="280" width="800" height="120" fill="#9ca3af" />
                <ellipse cx="400" cy="310" rx="80" ry="12" fill="#a16207" opacity="0.8"/>
                <circle cx="360" cy="315" r="8" fill="#374151"/>
                <circle cx="440" cy="315" r="8" fill="#374151"/>
                <ellipse cx="340" cy="260" rx="25" ry="30" fill="#d97706"/>
                <circle cx="340" cy="240" r="18" fill="#92400e"/>
                <ellipse cx="400" cy="230" rx="28" ry="35" fill="#3b82f6"/>
                <circle cx="400" cy="205" r="20" fill="#7c2d12"/>
                <ellipse cx="460" cy="265" rx="24" ry="30" fill="#fde047"/>
                <circle cx="460" cy="245" r="17" fill="#451a03"/>
            </svg>
            <div class="absolute inset-0 bg-gradient-to-b from-black/40 via-black/20 to-black/60"></div>
        </div>
        <div class="relative z-10 h-full flex flex-col items-center justify-center text-white px-4">
            <button id="musicBtn" class="absolute top-4 right-4 bg-white/20 backdrop-blur-sm p-3 rounded-full hover:bg-white/30 transition-all">
                <svg id="musicIcon" class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z"/>
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2"/>
                </svg>
            </button>
            <div class="text-center space-y-2 mb-6">
                <h1 class="text-5xl md:text-7xl font-bold drop-shadow-lg">Barrio de la Guita Tartessos y Rocío</h1>
                <p class="text-xl md:text-2xl drop-shadow-md opacity-90">🌊 Compartiendo la belleza de nuestra tierra 🌊</p>
            </div>
            <button onclick="window.open('https://www.facebook.com/groups/232838491302482', '_blank')" class="bg-white text-blue-600 px-8 py-4 rounded-full font-bold text-lg hover:bg-blue-50 transition-all transform hover:scale-105 shadow-xl">
                🔗 Visitar Grupo en Facebook
            </button>
        </div>
    </header>
    <main class="max-w-7xl mx-auto px-4 py-12">
        <div class="text-center mb-12">
            <h2 class="text-4xl font-bold text-gray-800 mb-4">Interactúa con la comunidad</h2>
            <p class="text-xl text-gray-600">Todas tus contribuciones serán publicadas en nuestro grupo de Facebook</p>
        </div>
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 mb-12">
            <button onclick="openModal('queja')" class="bg-gradient-to-br from-red-500 to-red-600 text-white p-8 rounded-2xl shadow-lg hover:shadow-2xl transition-all transform hover:scale-105">
                <svg class="w-12 h-12 mb-4 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"/></svg>
                <h3 class="text-2xl font-bold mb-2">Quejas</h3>
                <p class="text-red-100">Comparte tus inquietudes</p>
            </button>
            <button onclick="openModal('sugerencia')" class="bg-gradient-to-br from-blue-500 to-blue-600 text-white p-8 rounded-2xl shadow-lg hover:shadow-2xl transition-all transform hover:scale-105">
                <svg class="w-12 h-12 mb-4 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 10h4.764a2 2 0 011.789 2.894l-3.5 7A2 2 0 0115.263 21h-4.017c-.163 0-.326-.02-.485-.06L7 20m7-10V5a2 2 0 00-2-2h-.095c-.5 0-.905.405-.905.905 0 .714-.211 1.412-.608 2.006L7 11v9m7-10h-2M7 20H5a2 2 0 01-2-2v-6a2 2 0 012-2h2.5"/></svg>
                <h3 class="text-2xl font-bold mb-2">Sugerencias</h3>
                <p class="text-blue-100">Ayúdanos a mejorar</p>
            </button>
            <button onclick="openModal('felicitacion')" class="bg-gradient-to-br from-green-500 to-green-600 text-white p-8 rounded-2xl shadow-lg hover:shadow-2xl transition-all transform hover:scale-105">
                <svg class="w-12 h-12 mb-4 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"/></svg>
                <h3 class="text-2xl font-bold mb-2">Felicitaciones</h3>
                <p class="text-green-100">Celebra con nosotros</p>
            </button>
            <button onclick="openModal('foto')" class="bg-gradient-to-br from-purple-500 to-purple-600 text-white p-8 rounded-2xl shadow-lg hover:shadow-2xl transition-all transform hover:scale-105">
                <svg class="w-12 h-12 mb-4 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z"/></svg>
                <h3 class="text-2xl font-bold mb-2">Subir Fotos</h3>
                <p class="text-purple-100">Comparte momentos</p>
            </button>
            <button onclick="openModal('ayuda')" class="bg-gradient-to-br from-yellow-500 to-yellow-600 text-white p-8 rounded-2xl shadow-lg hover:shadow-2xl transition-all transform hover:scale-105">
                <svg class="w-12 h-12 mb-4 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8.228 9c.549-1.165 2.03-2 3.772-2 2.21 0 4 1.343 4 3 0 1.4-1.278 2.575-3.006 2.907-.542.104-.994.54-.994 1.093m0 3h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
                <h3 class="text-2xl font-bold mb-2">¿En qué puedo ayudarte?</h3>
                <p class="text-yellow-100">Pregunta lo que necesites</p>
            </button>
            <button onclick="openModal('moderador')" class="bg-gradient-to-br from-indigo-500 to-indigo-600 text-white p-8 rounded-2xl shadow-lg hover:shadow-2xl transition-all transform hover:scale-105">
                <svg class="w-12 h-12 mb-4 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/></svg>
                <h3 class="text-2xl font-bold mb-2">Ser Moderador</h3>
                <p class="text-indigo-100">Únete al equipo</p>
            </button>
            <button onclick="openModal('administrador')" class="bg-gradient-to-br from-pink-500 to-pink-600 text-white p-8 rounded-2xl shadow-lg hover:shadow-2xl transition-all transform hover:scale-105 md:col-span-2 lg:col-span-3">
                <svg class="w-12 h-12 mb-4 mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M18 9v3m0 0v3m0-3h3m-3 0h-3m-2-5a4 4 0 11-8 0 4 4 0 018 0zM3 20a6 6 0 0112 0v1H3v-1z"/></svg>
                <h3 class="text-2xl font-bold mb-2">Ser Administrador</h3>
                <p class="text-pink-100">Solicita ser administrador</p>
            </button>
        </div>
        <div class="bg-white rounded-3xl shadow-xl p-8 mb-12">
            <h2 class="text-3xl font-bold text-gray-800 mb-6">📷 Galería de Fotos</h2>
            <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
                <div class="aspect-square rounded-xl bg-gradient-to-br from-blue-400 to-cyan-300 flex items-center justify-center text-white font-semibold text-center p-4 shadow-md"><span class="text-sm">Ría de Huelva</span></div>
                <div class="aspect-square rounded-xl bg-gradient-to-br from-orange-400 to-pink-300 flex items-center justify-center text-white font-semibold text-center p-4 shadow-md"><span class="text-sm">Atardecer</span></div>
                <div class="aspect-square rounded-xl bg-gradient-to-br from-indigo-400 to-purple-300 flex items-center justify-center text-white font-semibold text-center p-4 shadow-md"><span class="text-sm">Puerto</span></div>
                <div class="aspect-square rounded-xl bg-gradient-to-br from-green-400 to-emerald-300 flex items-center justify-center text-white font-semibold text-center p-4 shadow-md"><span class="text-sm">Naturaleza</span></div>
            </div>
        </div>
    </main>
<div id="modal" class="hidden fixed inset-0 bg-black/50 backdrop-blur-sm flex items-center justify-center z-50 p-4">
        <div class="bg-white rounded-3xl shadow-2xl max-w-lg w-full p-6">
            <div class="flex justify-between items-center mb-6">
                <h3 id="modalTitle" class="text-2xl font-bold text-gray-800"></h3>
                <button onclick="closeModal()" class="text-gray-500 hover:text-gray-700">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
            </div>
            <form id="contactForm" class="space-y-4">
                <input type="text" id="nameInput" required class="w-full px-4 py-3 border-2 border-gray-300 rounded-xl" placeholder="Tu nombre">
                <input type="email" id="emailInput" required class="w-full px-4 py-3 border-2 border-gray-300 rounded-xl" placeholder="tu@email.com">
                <textarea id="messageInput" required rows="5" class="w-full px-4 py-3 border-2 border-gray-300 rounded-xl" placeholder="Tu mensaje..."></textarea>
                <div class="bg-blue-50 border-l-4 border-blue-500 p-4 rounded-lg">
                    <p class="text-sm text-blue-800">Tu mensaje será enviado a <strong>angelec43@gmail.com</strong></p>
                </div>
                <button type="submit" class="w-full bg-gradient-to-r from-blue-600 to-cyan-600 text-white py-4 rounded-xl font-bold">Enviar al Grupo</button>
            </form>
        </div>
    </div>
    <footer class="bg-gradient-to-r from-blue-800 to-cyan-800 text-white py-8">
        <div class="max-w-7xl mx-auto px-4 text-center">
            <p class="text-lg font-semibold mb-2">Barrio de la Guita Tartessos y Rocío</p>
            <p class="text-blue-200">Una comunidad orgullosa de su tierra 🌊</p>
            <p class="text-sm text-blue-300 mt-4">© 2026 - Todos los derechos reservados</p>
        </div>
    </footer>
    <script>
        const titles = {queja:'📝 Enviar Queja',sugerencia:'💡 Enviar Sugerencia',felicitacion:'🎉 Enviar Felicitación',foto:'📸 Subir Foto',ayuda:'❓ ¿En qué puedo ayudarte?',moderador:'🛡️ Solicitud de Moderador',administrador:'👑 Solicitud de Administrador'};
        let currentType = '';
        function openModal(type) {
            currentType = type;
            document.getElementById('modalTitle').textContent = titles[type];
            document.getElementById('modal').classList.remove('hidden');
        }
        function closeModal() {
            document.getElementById('modal').classList.add('hidden');
            document.getElementById('contactForm').reset();
        }
        document.getElementById('contactForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const name = document.getElementById('nameInput').value;
            const email = document.getElementById('emailInput').value;
            const message = document.getElementById('messageInput').value;
            const subject = encodeURIComponent(titles[currentType] + ' - ' + name);
            const body = encodeURIComponent('Nombre: ' + name + '\nEmail: ' + email + '\n\nMensaje:\n' + message);
            window.location.href = 'mailto:angelec43@gmail.com?subject=' + subject + '&body=' + body;
            alert('Tu ' + currentType + ' ha sido enviada!');
            closeModal();
        });
        let musicPlaying = false;
        let audioCtx = null;
        document.getElementById('musicBtn').addEventListener('click', function() {
            musicPlaying = !musicPlaying;
            if (musicPlaying) {
                audioCtx = new (window.AudioContext || window.webkitAudioContext)();
                playNote(523.25, 0, 0.3);
                playNote(659.25, 0.3, 0.3);
                playNote(783.99, 0.6, 0.3);
                document.getElementById('musicIcon').innerHTML = '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.536 8.464a5 5 0 010 7.072m2.828-9.9a9 9 0 010 12.728M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z"/>';
            } else {
                if(audioCtx) audioCtx.close();
                document.getElementById('musicIcon').innerHTML = '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2"/>';
            }
        });
        function playNote(freq, time, dur) {
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.frequency.value = freq;
            osc.type = 'sine';
            gain.gain.setValueAtTime(0, audioCtx.currentTime + time);
            gain.gain.linearRampToValueAtTime(0.3, audioCtx.currentTime + time + 0.01);
            gain.gain.linearRampToValueAtTime(0, audioCtx.currentTime + time + dur);
            osc.start(audioCtx.currentTime + time);
            osc.stop(audioCtx.currentTime + time + dur);
        }
    </script>
</body>
</html>

