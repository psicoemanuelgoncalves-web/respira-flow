[<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Respiração Pausada - MVP</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#5D5CDE'
                    }
                }
            }
        }
    </script>
    <style>
        .breathing-circle {
            transform: scale(1.0);
            transition: transform ease-in-out;
        }
        
        .breathing-circle.inhale {
            transform: scale(1.4);
        }
        
        .breathing-circle.exhale {
            transform: scale(1.0);
        }
        
        .pulse {
            animation: pulse 2s infinite;
        }
        
        @keyframes breathe {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.4); }
        }
        
        .custom-slider {
            -webkit-appearance: none;
            appearance: none;
            height: 6px;
            border-radius: 3px;
            background: #e5e7eb;
            outline: none;
        }
        
        .custom-slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background: #5D5CDE;
            cursor: pointer;
        }
        
        .custom-slider::-moz-range-thumb {
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background: #5D5CDE;
            cursor: pointer;
            border: none;
        }
    </style>
</head>
<body class="bg-white dark:bg-gray-900 text-gray-900 dark:text-white min-h-screen">
    <!-- Configuração -->
    <div id="configScreen" class="min-h-screen flex flex-col">
        <header class="bg-primary text-white p-4 shadow-lg">
            <h1 class="text-2xl font-bold text-center">Respiração Pausada</h1>
        </header>
        
        <main class="flex-1 p-6 max-w-md mx-auto w-full">
            <div class="space-y-8">
                <!-- Configuração de Inspiração -->
                <div class="space-y-3">
                    <label class="block text-lg font-medium">
                        Inspiração: <span id="inhaleDisplay" class="text-primary font-bold">4.0s</span>
                    </label>
                    <input 
                        type="range" 
                        id="inhaleSlider" 
                        min="1" 
                        max="10" 
                        step="0.5" 
                        value="4" 
                        class="custom-slider w-full dark:bg-gray-700"
                    >
                    <div class="flex justify-between text-sm text-gray-500 dark:text-gray-400">
                        <span>1s</span>
                        <span>10s</span>
                    </div>
                </div>
                
                <!-- Configuração de Expiração -->
                <div class="space-y-3">
                    <label class="block text-lg font-medium">
                        Expiração: <span id="exhaleDisplay" class="text-primary font-bold">8.0s</span>
                    </label>
                    <input 
                        type="range" 
                        id="exhaleSlider" 
                        min="1" 
                        max="15" 
                        step="0.5" 
                        value="8" 
                        class="custom-slider w-full dark:bg-gray-700"
                    >
                    <div class="flex justify-between text-sm text-gray-500 dark:text-gray-400">
                        <span>1s</span>
                        <span>15s</span>
                    </div>
                </div>
                
                <!-- Duração da Sessão -->
                <div class="space-y-3">
                    <label class="block text-lg font-medium">
                        Duração: <span id="durationDisplay" class="text-primary font-bold">5 min</span>
                    </label>
                    <input 
                        type="range" 
                        id="durationSlider" 
                        min="1" 
                        max="20" 
                        step="1" 
                        value="5" 
                        class="custom-slider w-full dark:bg-gray-700"
                    >
                    <div class="flex justify-between text-sm text-gray-500 dark:text-gray-400">
                        <span>1 min</span>
                        <span>20 min</span>
                    </div>
                </div>
                
                <!-- Exercícios de Respiração -->
                <div class="space-y-4">
                    <h3 class="text-xl font-bold text-gray-800 dark:text-white">Exercícios de Respiração</h3>
                    <p class="text-sm text-gray-600 dark:text-gray-400">Escolha o exercício ideal para seu momento</p>
                    
                    <div class="grid grid-cols-1 gap-4">
                        <!-- Respiração Constante -->
                        <div onclick="setPreset(5, 5, 5)" class="cursor-pointer group">
                            <div class="bg-gradient-to-br from-green-100 to-green-200 dark:from-green-800 dark:to-green-900 p-6 rounded-2xl shadow-sm hover:shadow-md transition-all duration-300 group-hover:scale-[1.02]">
                                <div class="flex items-start justify-between mb-3">
                                    <div class="flex items-center space-x-3">
                                        <div class="w-10 h-10 bg-green-500 rounded-xl flex items-center justify-center">
                                            <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path>
                                            </svg>
                                        </div>
                                        <div>
                                            <h4 class="font-bold text-green-800 dark:text-green-200 text-lg">Respiração Constante</h4>
                                            <p class="text-green-700 dark:text-green-300 text-sm">5s + 5s</p>
                                        </div>
                                    </div>
                                </div>
                                <p class="text-green-700 dark:text-green-300 text-sm mb-4">A Respiração Constante ajuda a relaxar e focar. Ideal para iniciantes.</p>
                                <div class="flex items-center justify-between">
                                    <span class="text-xs text-green-600 dark:text-green-400 bg-green-50 dark:bg-green-800/50 px-2 py-1 rounded-full">Equilibrio</span>
                                </div>
                            </div>
                        </div>

                        <!-- Respiração Caixa -->
                        <div onclick="setPreset(4, 4, 5)" class="cursor-pointer group">
                            <div class="bg-gradient-to-br from-blue-100 to-blue-200 dark:from-blue-800 dark:to-blue-900 p-6 rounded-2xl shadow-sm hover:shadow-md transition-all duration-300 group-hover:scale-[1.02]">
                                <div class="flex items-start justify-between mb-3">
                                    <div class="flex items-center space-x-3">
                                        <div class="w-10 h-10 bg-blue-500 rounded-xl flex items-center justify-center">
                                            <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                                            </svg>
                                        </div>
                                        <div>
                                            <h4 class="font-bold text-blue-800 dark:text-blue-200 text-lg">Respiração Caixa</h4>
                                            <p class="text-blue-700 dark:text-blue-300 text-sm">4s + 4s</p>
                                        </div>
                                    </div>
                                </div>
                                <p class="text-blue-700 dark:text-blue-300 text-sm mb-4">A Respiração Caixa é um poderoso alívio ao estresse. Promove calma e concentração.</p>
                                <div class="flex items-center justify-between">
                                    <span class="text-xs text-blue-600 dark:text-blue-400 bg-blue-50 dark:bg-blue-800/50 px-2 py-1 rounded-full">Concentração</span>
                                </div>
                            </div>
                        </div>

                        <!-- Respiração 4-7-8 -->
                        <div onclick="setPreset(4, 8, 5)" class="cursor-pointer group">
                            <div class="bg-gradient-to-br from-purple-100 to-purple-200 dark:from-purple-800 dark:to-purple-900 p-6 rounded-2xl shadow-sm hover:shadow-md transition-all duration-300 group-hover:scale-[1.02]">
                                <div class="flex items-start justify-between mb-3">
                                    <div class="flex items-center space-x-3">
                                        <div class="w-10 h-10 bg-purple-500 rounded-xl flex items-center justify-center">
                                            <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"></path>
                                            </svg>
                                        </div>
                                        <div>
                                            <h4 class="font-bold text-purple-800 dark:text-purple-200 text-lg">Respiração 4-8</h4>
                                            <p class="text-purple-700 dark:text-purple-300 text-sm">4s + 8s</p>
                                        </div>
                                    </div>
                                </div>
                                <p class="text-purple-700 dark:text-purple-300 text-sm mb-4">A Respiração 4-8 promove relaxamento profundo. Ideal para reduzir ansiedade.</p>
                                <div class="flex items-center justify-between">
                                    <span class="text-xs text-purple-600 dark:text-purple-400 bg-purple-50 dark:bg-purple-800/50 px-2 py-1 rounded-full">Relaxamento</span>
                                </div>
                            </div>
                        </div>

                        <!-- Respiração Energizante -->
                        <div onclick="setPreset(6, 4, 5)" class="cursor-pointer group">
                            <div class="bg-gradient-to-br from-orange-100 to-orange-200 dark:from-orange-800 dark:to-orange-900 p-6 rounded-2xl shadow-sm hover:shadow-md transition-all duration-300 group-hover:scale-[1.02]">
                                <div class="flex items-start justify-between mb-3">
                                    <div class="flex items-center space-x-3">
                                        <div class="w-10 h-10 bg-orange-500 rounded-xl flex items-center justify-center">
                                            <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"></path>
                                            </svg>
                                        </div>
                                        <div>
                                            <h4 class="font-bold text-orange-800 dark:text-orange-200 text-lg">Respiração Energizante</h4>
                                            <p class="text-orange-700 dark:text-orange-300 text-sm">6s + 4s</p>
                                        </div>
                                    </div>
                                </div>
                                <p class="text-orange-700 dark:text-orange-300 text-sm mb-4">A Respiração Energizante aumenta o foco e a energia. Perfeita para começar o dia.</p>
                                <div class="flex items-center justify-between">
                                    <span class="text-xs text-orange-600 dark:text-orange-400 bg-orange-50 dark:bg-orange-800/50 px-2 py-1 rounded-full">Energia</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Configuração Personalizada -->
                <div class="space-y-3 p-4 bg-gray-50 dark:bg-gray-800 rounded-2xl">
                    <h4 class="font-semibold text-gray-700 dark:text-gray-300 flex items-center">
                        <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6V4m0 2a2 2 0 100 4m0-4a2 2 0 110 4m-6 8a2 2 0 100-4m0 4a2 2 0 100 4m0-4v2m0-6V4m6 6v10m6-2a2 2 0 100-4m0 4a2 2 0 100 4m0-4v2m0-6V4"></path>
                        </svg>
                        Personalizado
                    </h4>
                
                <!-- Botões de Ação -->
                <div class="space-y-3 pt-4">
                    <button 
                        onclick="startSession()" 
                        class="w-full bg-primary text-white py-4 px-6 rounded-lg text-lg font-semibold hover:bg-opacity-90 transition-colors"
                    >
                        INICIAR SESSÃO
                    </button>
                </div>
            </div>
        </main>
    </div>
    
    <!-- Sessão de Respiração -->
    <div id="sessionScreen" class="hidden min-h-screen flex flex-col bg-gradient-to-br from-blue-50 to-blue-100 dark:from-gray-900 dark:to-gray-800">
        <header class="p-4 flex justify-between items-center">
            <button 
                onclick="stopSession()" 
                class="text-red-600 dark:text-red-400 hover:text-red-800 dark:hover:text-red-300"
            >
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                </svg>
            </button>
            
            <div class="text-center">
                <div id="sessionTimer" class="text-2xl font-bold">5:00</div>
                <div class="text-sm text-gray-600 dark:text-gray-400">restante</div>
            </div>
            
            <div class="text-center">
                <div id="cycleCounter" class="text-xl font-semibold">0</div>
                <div class="text-sm text-gray-600 dark:text-gray-400">ciclos</div>
            </div>
        </header>
        
        <main class="flex-1 flex flex-col items-center p-6 pt-12">
            <!-- Círculo de Respiração -->
            <div class="flex-1 flex items-center justify-center min-h-0">
                <div class="relative mb-16">
                    <div 
                        id="breathingCircle" 
                        class="breathing-circle w-48 h-48 rounded-full bg-gradient-to-br from-blue-400 to-blue-600 shadow-lg flex items-center justify-center"
                    >
                        <div class="text-white text-center">
                            <div id="breathingInstruction" class="text-2xl font-bold mb-2">Prepare-se</div>
                            <div id="breathingTimer" class="text-lg">3</div>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- Controles -->
            <div class="flex flex-col space-y-3 items-center">
                <div class="flex space-x-4">
                    <button 
                        id="pauseBtn" 
                        onclick="togglePause()" 
                        class="bg-yellow-500 hover:bg-yellow-600 text-white px-6 py-3 rounded-lg font-medium transition-colors"
                    >
                        Pausar
                    </button>
                    <button 
                        onclick="stopSession()" 
                        class="bg-red-500 hover:bg-red-600 text-white px-6 py-3 rounded-lg font-medium transition-colors"
                    >
                        Parar
                    </button>
                </div>
                
                <!-- Botão adicional de retorno -->
                <button 
                    onclick="forceReturnHome()" 
                    class="flex items-center space-x-2 text-gray-600 dark:text-gray-400 hover:text-gray-800 dark:hover:text-gray-200 text-sm font-medium transition-colors"
                >
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
                    </svg>
                    <span>Voltar ao Início</span>
                </button>
            </div>
            
            <!-- Configuração Atual -->
            <div class="mt-8 text-center text-gray-600 dark:text-gray-400">
                <div class="text-sm">
                    Inspiração: <span id="currentInhale">4.0s</span> | 
                    Expiração: <span id="currentExhale">8.0s</span>
                </div>
            </div>
        </main>
    </div>
    


    <script>
        // Dark mode setup
        if (window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches) {
            document.documentElement.classList.add('dark');
        }
        window.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', event => {
            if (event.matches) {
                document.documentElement.classList.add('dark');
            } else {
                document.documentElement.classList.remove('dark');
            }
        });

        // App state
        let currentState = {
            inhaleTime: 4,
            exhaleTime: 8,
            duration: 5,
            isRunning: false,
            isPaused: false,
            currentPhase: 'prepare', // prepare, inhale, exhale
            cycleCount: 0,
            sessionInterval: null,
            phaseInterval: null,
            prepInterval: null,
            remainingTime: 0,
            phaseRemainingTime: 0
        };

        // DOM elements
        const inhaleSlider = document.getElementById('inhaleSlider');
        const exhaleSlider = document.getElementById('exhaleSlider');
        const durationSlider = document.getElementById('durationSlider');
        const inhaleDisplay = document.getElementById('inhaleDisplay');
        const exhaleDisplay = document.getElementById('exhaleDisplay');
        const durationDisplay = document.getElementById('durationDisplay');

        // Initialize sliders
        function initializeSliders() {
            inhaleSlider.addEventListener('input', (e) => {
                currentState.inhaleTime = parseFloat(e.target.value);
                inhaleDisplay.textContent = currentState.inhaleTime.toFixed(1) + 's';
            });

            exhaleSlider.addEventListener('input', (e) => {
                currentState.exhaleTime = parseFloat(e.target.value);
                exhaleDisplay.textContent = currentState.exhaleTime.toFixed(1) + 's';
            });

            durationSlider.addEventListener('input', (e) => {
                currentState.duration = parseInt(e.target.value);
                durationDisplay.textContent = currentState.duration + ' min';
            });
        }

        // Set preset values
        function setPreset(inhale, exhale, duration) {
            currentState.inhaleTime = inhale;
            currentState.exhaleTime = exhale;
            currentState.duration = duration;
            
            inhaleSlider.value = inhale;
            exhaleSlider.value = exhale;
            durationSlider.value = duration;
            
            inhaleDisplay.textContent = inhale.toFixed(1) + 's';
            exhaleDisplay.textContent = exhale.toFixed(1) + 's';
            durationDisplay.textContent = duration + ' min';
        }

        // Start breathing session
        function startSession() {
            currentState.isRunning = true;
            currentState.isPaused = false;
            currentState.cycleCount = 0;
            currentState.remainingTime = currentState.duration * 60; // Convert to seconds
            currentState.currentPhase = 'prepare';
            currentState.phaseRemainingTime = 3; // 3 second countdown

            // Update UI elements
            document.getElementById('currentInhale').textContent = currentState.inhaleTime.toFixed(1) + 's';
            document.getElementById('currentExhale').textContent = currentState.exhaleTime.toFixed(1) + 's';
            
            showScreen('sessionScreen');
            startPreparation();
        }

        // Start preparation countdown
        function startPreparation() {
            document.getElementById('breathingInstruction').textContent = 'Prepare-se';
            document.getElementById('breathingTimer').textContent = currentState.phaseRemainingTime;
            
            currentState.prepInterval = setInterval(() => {
                if (!currentState.isRunning) {
                    clearInterval(currentState.prepInterval);
                    return;
                }
                
                currentState.phaseRemainingTime--;
                document.getElementById('breathingTimer').textContent = currentState.phaseRemainingTime;
                
                if (currentState.phaseRemainingTime <= 0) {
                    clearInterval(currentState.prepInterval);
                    currentState.prepInterval = null;
                    startBreathingCycle();
                }
            }, 1000);
        }

        // Start breathing cycle
        function startBreathingCycle() {
            updateSessionTimer();
            startInhalePhase();
            
            // Start session timer
            currentState.sessionInterval = setInterval(() => {
                if (!currentState.isPaused && currentState.isRunning) {
                    currentState.remainingTime--;
                    updateSessionTimer();
                    
                    if (currentState.remainingTime <= 0) {
                        currentState.remainingTime = 0; // Prevent negative values
                        updateSessionTimer();
                        completeSession();
                    }
                }
            }, 1000);
        }

        // Start inhale phase
        function startInhalePhase() {
            if (!currentState.isRunning) return;
            
            currentState.currentPhase = 'inhale';
            currentState.phaseRemainingTime = 0; // Start from 0 for crescente count
            
            const circle = document.getElementById('breathingCircle');
            const instruction = document.getElementById('breathingInstruction');
            const timer = document.getElementById('breathingTimer');
            
            instruction.textContent = 'Inspire';
            timer.textContent = '0.0';
            
            // Set transition duration to match inhale time and start expanding
            circle.style.transitionDuration = `${currentState.inhaleTime}s`;
            circle.classList.remove('exhale');
            circle.classList.add('inhale');
            
            currentState.phaseInterval = setInterval(() => {
                if (!currentState.isPaused) {
                    currentState.phaseRemainingTime += 0.1;
                    timer.textContent = Math.min(currentState.inhaleTime, currentState.phaseRemainingTime).toFixed(1);
                    
                    if (currentState.phaseRemainingTime >= currentState.inhaleTime) {
                        clearInterval(currentState.phaseInterval);
                        startExhalePhase();
                    }
                }
            }, 100);
        }



        // Start exhale phase
        function startExhalePhase() {
            if (!currentState.isRunning) return;
            
            currentState.currentPhase = 'exhale';
            currentState.phaseRemainingTime = 0; // Start from 0 for crescente count
            
            const circle = document.getElementById('breathingCircle');
            const instruction = document.getElementById('breathingInstruction');
            const timer = document.getElementById('breathingTimer');
            
            instruction.textContent = 'Expire';
            timer.textContent = '0.0';
            
            // Set transition duration to match exhale time and start contracting
            circle.style.transitionDuration = `${currentState.exhaleTime}s`;
            circle.classList.remove('inhale');
            circle.classList.add('exhale');
            
            currentState.phaseInterval = setInterval(() => {
                if (!currentState.isPaused) {
                    currentState.phaseRemainingTime += 0.1;
                    timer.textContent = Math.min(currentState.exhaleTime, currentState.phaseRemainingTime).toFixed(1);
                    
                    if (currentState.phaseRemainingTime >= currentState.exhaleTime) {
                        clearInterval(currentState.phaseInterval);
                        currentState.cycleCount++;
                        document.getElementById('cycleCounter').textContent = currentState.cycleCount;
                        
                        if (currentState.isRunning) {
                            startInhalePhase();
                        }
                    }
                }
            }, 100);
        }

        // Update session timer display
        function updateSessionTimer() {
            const minutes = Math.floor(currentState.remainingTime / 60);
            const seconds = currentState.remainingTime % 60;
            document.getElementById('sessionTimer').textContent = 
                `${minutes}:${seconds.toString().padStart(2, '0')}`;
        }

        // Toggle pause/resume
        function togglePause() {
            currentState.isPaused = !currentState.isPaused;
            const pauseBtn = document.getElementById('pauseBtn');
            
            if (currentState.isPaused) {
                pauseBtn.textContent = 'Retomar';
                document.getElementById('breathingInstruction').textContent = 'Pausado';
            } else {
                pauseBtn.textContent = 'Pausar';
                if (currentState.currentPhase === 'inhale') {
                    document.getElementById('breathingInstruction').textContent = 'Inspire';
                } else if (currentState.currentPhase === 'exhale') {
                    document.getElementById('breathingInstruction').textContent = 'Expire';
                }
            }
        }

        // Stop session
        function stopSession() {
            const wasCompleted = currentState.remainingTime <= 0;
            
            // Clear all intervals - including the preparation interval
            currentState.isRunning = false;
            currentState.isPaused = false;
            clearInterval(currentState.sessionInterval);
            clearInterval(currentState.phaseInterval);
            clearInterval(currentState.prepInterval);
            
            // Reset interval references
            currentState.sessionInterval = null;
            currentState.phaseInterval = null;
            currentState.prepInterval = null;
            

            
            // Reset circle and UI state
            const circle = document.getElementById('breathingCircle');
            circle.classList.remove('inhale', 'exhale');
            circle.style.transitionDuration = '';
            
            // Reset UI elements to initial state
            document.getElementById('breathingInstruction').textContent = 'Prepare-se';
            document.getElementById('breathingTimer').textContent = '3';
            document.getElementById('pauseBtn').textContent = 'Pausar';
            document.getElementById('cycleCounter').textContent = '0';
            document.getElementById('sessionTimer').textContent = `${currentState.duration}:00`;
            
            // Reset state completely
            currentState.cycleCount = 0;
            currentState.currentPhase = 'prepare';
            currentState.phaseRemainingTime = 0;
            currentState.remainingTime = 0;
            
            // Force return to config screen
            showScreen('configScreen');
        }

        // Complete session
        function completeSession() {
            // Stop all breathing intervals immediately
            currentState.isRunning = false;
            clearInterval(currentState.phaseInterval);
            clearInterval(currentState.sessionInterval);
            clearInterval(currentState.prepInterval);
            
            // Reset intervals
            currentState.phaseInterval = null;
            currentState.sessionInterval = null;
            currentState.prepInterval = null;
            
            // Stop circle animation
            const circle = document.getElementById('breathingCircle');
            circle.classList.remove('inhale', 'exhale');
            circle.style.transitionDuration = '';
            
            // Show completion message
            document.getElementById('breathingInstruction').textContent = 'Concluído!';
            document.getElementById('breathingTimer').textContent = '✓';
            
            setTimeout(() => {
                stopSession();
            }, 2000);
        }



        // Show screen
        function showScreen(screenId) {
            const screens = ['configScreen', 'sessionScreen'];
            screens.forEach(id => {
                const element = document.getElementById(id);
                if (element) {
                    if (id === screenId) {
                        element.classList.remove('hidden');
                    } else {
                        element.classList.add('hidden');
                    }
                }
            });
        }

        // Show config screen
        function showConfig() {
            showScreen('configScreen');
        }

        // Force return to home (emergency button)
        function forceReturnHome() {
            // Force stop everything
            currentState.isRunning = false;
            currentState.isPaused = false;
            
            // Clear all possible intervals
            if (currentState.sessionInterval) {
                clearInterval(currentState.sessionInterval);
                currentState.sessionInterval = null;
            }
            if (currentState.phaseInterval) {
                clearInterval(currentState.phaseInterval);
                currentState.phaseInterval = null;
            }
            if (currentState.prepInterval) {
                clearInterval(currentState.prepInterval);
                currentState.prepInterval = null;
            }
            
            // Reset state completely
            currentState.cycleCount = 0;
            currentState.currentPhase = 'prepare';
            currentState.phaseRemainingTime = 0;
            currentState.remainingTime = 0;
            
            // Reset UI
            const circle = document.getElementById('breathingCircle');
            if (circle) {
                circle.classList.remove('inhale', 'exhale');
                circle.style.transitionDuration = '';
            }
            
            // Force navigation to home
            showScreen('configScreen');
        }

        // Initialize app
        initializeSliders();
    </script>
</body>
</html>
](https://poe.com/preview/kf9s4QZfjoUW9CmF310j)
