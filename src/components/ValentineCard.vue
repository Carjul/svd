<script setup>
import { ref, computed } from "vue";

const props = defineProps({
    recipientName: {
        type: String,
        default: "Yeraldine Lambraño",
    },
    senderName: {
        type: String,
        default: "Carlos Ramos",
    },
});

const isFlipped = ref(false);
const cardElement = ref(null);
const mouseX = ref(0);
const mouseY = ref(0);

const handleMouseMove = (event) => {
    if (!cardElement.value) return;
    const rect = cardElement.value.getBoundingClientRect();
    const x = event.clientX - rect.left;
    const y = event.clientY - rect.top;

    mouseX.value = (x / rect.width - 0.5) * 2;
    mouseY.value = (y / rect.height - 0.5) * 2;
};

const handleMouseLeave = () => {
    mouseX.value = 0;
    mouseY.value = 0;
};

const toggleFlip = () => {
    isFlipped.value = !isFlipped.value;
};

const cardTransform = computed(() => {
    const rotateX = mouseY.value * -15;
    const rotateY = mouseX.value * 15;
    return `perspective(1100px) rotateX(${rotateX}deg) rotateY(${rotateY}deg)`;
});

const sparklePoints = Array.from({ length: 20 }).map(() => ({
    top: Math.random() * 100,
    left: Math.random() * 100,
    size: 4 + Math.random() * 8,
    delay: Math.random() * 3,
}));

const sparkStyle = (index) => {
    const point = sparklePoints[index - 1];
    if (!point) return {};
    return {
        top: `${point.top}%`,
        left: `${point.left}%`,
        width: `${point.size}px`,
        height: `${point.size}px`,
        animationDelay: `${point.delay}s`,
    };
};
</script>

<template>
    <div
        class="relative w-[360px] h-[500px] cursor-pointer select-none"
        @mousemove="handleMouseMove"
        @mouseleave="handleMouseLeave"
        @click="toggleFlip"
    >
        <!-- Outer glow -->
        <div
            class="absolute inset-0 blur-3xl bg-pink-400/30 rounded-[42px] animate-aura pointer-events-none"
        />
        <div
            ref="cardElement"
            class="relative w-full h-full transition-transform duration-200 ease-out preserve-3d"
            :style="{ transform: cardTransform }"
        >
            <div
                class="relative w-full h-full transition-all duration-700 preserve-3d"
                :class="{ 'rotate-y-180': isFlipped }"
            >
                <!-- Front face -->
                <div
                    class="absolute w-full h-full backface-hidden rounded-[36px] shadow-3xl overflow-hidden bg-gradient-to-br from-rose-50 via-pink-100 to-rose-200 flex flex-col items-center justify-center p-6 border-[7px] border-pink-500 ring-4 ring-pink-200/50"
                >
                    <!-- shimmer overlay -->
                    <div class="absolute inset-0 pointer-events-none">
                        <div
                            class="absolute inset-0 bg-gradient-to-tr from-white/20 via-transparent to-white/20 opacity-60 mix-blend-screen"
                        />
                        <div class="absolute inset-0 sparkle-field">
                            <span
                                v-for="n in 20"
                                :key="`spark-front-${n}`"
                                class="spark-dot"
                                :style="sparkStyle(n)"
                            />
                        </div>
                    </div>

                    <!-- Floating doodles -->
                    <div
                        class="absolute inset-0 overflow-hidden pointer-events-none opacity-35"
                    >
                        <span
                            class="float-heart text-3xl top-4 left-6"
                            style="animation-delay: 0s"
                            >💖</span
                        >
                        <span
                            class="float-heart text-2xl top-10 right-6"
                            style="animation-delay: 0.8s"
                            >💞</span
                        >
                        <span
                            class="float-heart text-4xl bottom-16 left-10"
                            style="animation-delay: 0.4s"
                            >💗</span
                        >
                        <span
                            class="float-heart text-2xl bottom-8 right-8"
                            style="animation-delay: 1.2s"
                            >💓</span
                        >
                        <span
                            class="float-heart text-2xl top-1/2 left-2"
                            style="animation-delay: 1.6s"
                            >💝</span
                        >
                        <span
                            class="float-heart text-3xl top-1/3 right-4"
                            style="animation-delay: 2s"
                            >💘</span
                        >
                        <span
                            class="float-heart text-2xl bottom-1/3 right-8"
                            style="animation-delay: 2.4s"
                            >💐</span
                        >
                        <span
                            class="float-heart text-3xl top-2/3 left-6"
                            style="animation-delay: 2.8s"
                            >🌸</span
                        >
                    </div>

                    <!-- Bear background -->
                    <div
                        class="absolute inset-0 flex items-center justify-center pointer-events-none opacity-25 scale-150 translate-y-10"
                    >
                        <svg viewBox="0 0 200 200" class="w-full h-full">
                            <path
                                fill="#d7b48c"
                                d="M60,140 Q50,180 80,190 H120 Q150,180 140,140 Z"
                            />
                            <circle cx="100" cy="100" r="50" fill="#d7b48c" />
                            <circle cx="65" cy="70" r="15" fill="#d7b48c" />
                            <circle cx="135" cy="70" r="15" fill="#d7b48c" />
                            <circle cx="65" cy="70" r="8" fill="#f5b27b" />
                            <circle cx="135" cy="70" r="8" fill="#f5b27b" />
                            <circle cx="85" cy="95" r="5" fill="#333" />
                            <circle cx="115" cy="95" r="5" fill="#333" />
                            <ellipse
                                cx="100"
                                cy="112"
                                rx="16"
                                ry="11"
                                fill="#f5b27b"
                            />
                            <path
                                d="M90,112 Q100,120 110,112"
                                stroke="#444"
                                stroke-width="3"
                                fill="none"
                                stroke-linecap="round"
                            />
                            <path
                                fill="#ff7bab"
                                stroke="#ff3b98"
                                stroke-width="2.5"
                                d="M100,150 C100,110 55,110 55,150 C55,180 100,200 100,200 C100,200 145,180 145,150 C145,110 100,110 100,150 Z"
                            />
                        </svg>
                    </div>

                    <div
                        class="relative z-10 flex flex-col items-center gap-4 text-center"
                    >
                        <p
                            class="text-sm uppercase tracking-[0.4em] text-pink-400"
                        >
                            14 de Febrero
                        </p>
                        <h1
                            class="text-4xl font-bold text-pink-600 font-serif drop-shadow-sm animate-pulse"
                        >
                            Feliz San Valentín
                        </h1>
                        <p
                            class="text-lg text-rose-500 font-handwriting leading-snug"
                        >
                            Para:
                            <span
                                class="block text-3xl font-serif text-pink-600 mt-1"
                                >{{ recipientName }}</span
                            >
                        </p>
                    </div>

                    <div
                        class="mt-auto relative z-10 text-xs text-pink-600 bg-white/70 px-5 py-2 rounded-full shadow-sm animate-bounce"
                    >
                        Toca para ver el mensaje ✨
                    </div>
                </div>

                <!-- Back face -->
                <div
                    class="absolute w-full h-full backface-hidden rotate-y-180 rounded-[36px] shadow-3xl overflow-hidden bg-white/95 backdrop-blur-md flex flex-col items-center justify-center p-8 border-[7px] border-pink-300 ring-4 ring-pink-100/50"
                >
                    <div
                        class="absolute top-0 left-0 w-full h-3 bg-gradient-to-r from-pink-300 via-rose-300 to-pink-300"
                    />

                    <!-- Pulsing heart -->
                    <div
                        class="absolute inset-0 flex items-center justify-center pointer-events-none opacity-30 animate-heartbeat"
                    >
                        <svg viewBox="0 0 200 200" class="w-[260px] h-[260px]">
                            <defs>
                                <linearGradient
                                    id="backHeart"
                                    x1="0%"
                                    y1="0%"
                                    x2="100%"
                                    y2="100%"
                                >
                                    <stop offset="0%" stop-color="#ff99c8" />
                                    <stop offset="100%" stop-color="#ff4f8b" />
                                </linearGradient>
                            </defs>
                            <path
                                fill="url(#backHeart)"
                                d="M100,50 C100,20 55,20 55,55 C55,90 100,125 100,125 C100,125 145,90 145,55 C145,20 100,20 100,50 Z"
                            />
                        </svg>
                    </div>

                    <div class="text-center space-y-5 relative z-10 px-2">
                        <p
                            class="text-lg text-gray-700 font-serif italic leading-relaxed"
                        >
                            <span
                                class="text-5xl text-pink-200 absolute -top-8 -left-2"
                                >“</span
                            >
                            Cada día a tu lado es un capítulo lleno de magia.
                            Gracias por convertir mi historia en la más hermosa.
                            <span
                                class="text-5xl text-pink-200 absolute -bottom-10 -right-2"
                                >”</span
                            >
                        </p>

                        <div class="flex justify-center gap-2">
                            <span
                                class="mini-dot bg-pink-300"
                                style="animation-delay: 0s"
                            />
                            <span
                                class="mini-dot bg-pink-400"
                                style="animation-delay: 0.15s"
                            />
                            <span
                                class="mini-dot bg-pink-500"
                                style="animation-delay: 0.3s"
                            />
                        </div>

                        <div class="space-y-1">
                            <p
                                class="text-xs font-semibold tracking-[0.4em] text-gray-500 uppercase"
                            >
                                Con todo mi amor
                            </p>
                            <p
                                class="text-3xl font-script text-pink-600 drop-shadow-sm -rotate-1"
                            >
                                {{ senderName }}
                            </p>
                        </div>
                    </div>

                    <span
                        class="absolute bottom-5 text-[11px] tracking-[0.3em] text-gray-400 uppercase"
                    >
                        Toca para volver
                    </span>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
.preserve-3d {
    transform-style: preserve-3d;
}

.backface-hidden {
    backface-visibility: hidden;
}

.rotate-y-180 {
    transform: rotateY(180deg);
}

.shadow-3xl {
    box-shadow: 0 30px 65px rgba(190, 24, 93, 0.35);
}

.animate-aura {
    animation: aura 7s ease-in-out infinite;
}

.sparkle-field {
    inset: 0;
    position: absolute;
}

.spark-dot {
    position: absolute;
    width: 6px;
    height: 6px;
    background: radial-gradient(circle, rgba(255, 255, 255, 0.9), transparent);
    border-radius: 9999px;
    animation: twinkle 3s ease-in-out infinite;
}

.float-heart {
    position: absolute;
    animation: float 6s ease-in-out infinite;
}

.animate-heartbeat {
    animation: heartbeat 4s ease-in-out infinite;
}

.mini-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    animation: bounce 1.2s infinite;
}

@keyframes aura {
    0%,
    100% {
        opacity: 0.4;
        transform: scale(0.9);
    }
    50% {
        opacity: 0.8;
        transform: scale(1.05);
    }
}

@keyframes float {
    0%,
    100% {
        transform: translateY(0);
    }
    50% {
        transform: translateY(-10px);
    }
}

@keyframes twinkle {
    0%,
    100% {
        opacity: 0;
        transform: scale(0.6);
    }
    50% {
        opacity: 1;
        transform: scale(1.2);
    }
}

@keyframes heartbeat {
    0%,
    100% {
        transform: scale(0.92);
        opacity: 0.3;
    }
    50% {
        transform: scale(1.05);
        opacity: 0.6;
    }
}

@keyframes bounce {
    0%,
    100% {
        transform: translateY(0);
    }
    50% {
        transform: translateY(-6px);
    }
}

.font-serif {
    font-family: "Playfair Display", serif;
}

.font-handwriting {
    font-family: "Shadows Into Light", cursive;
}

.font-script {
    font-family: "Dancing Script", cursive;
}
</style>
