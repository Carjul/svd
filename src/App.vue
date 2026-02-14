<script setup>
import ValentineCard from "./components/ValentineCard.vue";
import { computed } from "vue";

const urlParams = new URLSearchParams(window.location.search);

const recipientName = computed(
    () => urlParams.get("recipient") || "Yeraldine Lambraño",
);
const senderName = computed(() => urlParams.get("sender") || "Carlos Ramos");

const SPARKLES = Array.from({ length: 30 }).map(() => ({
    left: Math.random() * 100,
    top: Math.random() * 100,
    size: 4 + Math.random() * 6,
    delay: Math.random() * 5,
}));

const sparkleStyle = (index) => {
    const sparkle = SPARKLES[index];
    return {
        left: `${sparkle.left}%`,
        top: `${sparkle.top}%`,
        width: `${sparkle.size}px`,
        height: `${sparkle.size}px`,
        animationDelay: `${sparkle.delay}s`,
    };
};
</script>

<template>
    <div
        class="h-screen w-full bg-gradient-to-br from-[#14000b] via-[#2d0630] to-[#020104] flex items-center justify-center overflow-hidden relative font-sans text-white"
    >
        <!-- Layered glow clouds -->
        <div class="absolute inset-0 pointer-events-none">
            <div
                class="absolute -top-32 -left-24 w-[520px] h-[520px] bg-pink-500/20 blur-[140px] animate-throb"
            ></div>
            <div
                class="absolute top-1/3 right-0 w-[460px] h-[460px] bg-purple-700/20 blur-[150px] animate-throb delay-500"
            ></div>
            <div
                class="absolute bottom-0 left-1/4 w-[560px] h-[560px] bg-fuchsia-500/15 blur-[180px] animate-throb-slow"
            ></div>
        </div>

        <!-- Sparkles and flowing hearts -->
        <div class="absolute inset-0 overflow-hidden pointer-events-none">
            <div
                v-for="(_, index) in SPARKLES"
                :key="`sparkle-${index}`"
                class="sparkle"
                :style="sparkleStyle(index)"
            ></div>

            <div class="heart-trail trail-one">
                <span>💗</span>
                <span>💞</span>
                <span>💖</span>
            </div>
            <div class="heart-trail trail-two">
                <span>💘</span>
                <span>💝</span>
                <span>💕</span>
            </div>
            <div class="heart-trail trail-three">
                <span>💓</span>
                <span>💟</span>
                <span>💞</span>
            </div>
        </div>

        <!-- Pedestal glow -->
        <div class="absolute bottom-24 w-[420px] h-40">
            <div
                class="absolute inset-x-6 bottom-6 h-24 rounded-full bg-gradient-to-r from-pink-400/40 via-white/20 to-pink-400/40 blur-3xl animate-aura"
            ></div>
            <div
                class="absolute inset-0 h-16 rounded-full bg-gradient-to-r from-purple-400/30 via-pink-500/35 to-purple-400/30 blur-2xl opacity-75"
            ></div>
            <div
                class="absolute inset-x-10 bottom-3 h-10 rounded-full bg-white/40 blur-xl opacity-60"
            ></div>
        </div>

        <!-- Card glow spotlight -->
        <div
            class="absolute inset-0 flex items-center justify-center pointer-events-none"
        >
            <div
                class="w-[460px] h-[460px] rounded-full bg-gradient-to-br from-white/12 via-transparent to-transparent blur-2xl animate-spot"
            ></div>
        </div>

        <!-- Main content -->
        <main class="relative z-10 flex flex-col items-center gap-8 p-4">
            <ValentineCard
                :recipient-name="recipientName"
                :sender-name="senderName"
            />
        </main>
    </div>
</template>

<style scoped>
.sparkle {
    position: absolute;
    background: radial-gradient(circle, #ffffff, transparent);
    border-radius: 9999px;
    animation: twinkle 3.4s infinite ease-in-out;
    opacity: 0;
}

.heart-trail {
    position: absolute;
    display: flex;
    gap: 0.25rem;
    font-size: 2.1rem;
    opacity: 0.18;
}

.trail-one {
    top: 12%;
    left: 8%;
    animation: wave 13s linear infinite;
}

.trail-two {
    bottom: 18%;
    right: 6%;
    animation: wave-reverse 16s linear infinite;
}

.trail-three {
    top: 22%;
    right: 18%;
    animation: wave 19s linear infinite;
}

.animate-throb {
    animation: throb 9s ease-in-out infinite;
}

.animate-throb-slow {
    animation: throb 13s ease-in-out infinite;
}

.animate-aura {
    animation: aura 6s ease-in-out infinite;
}

.animate-spot {
    animation: spotPulse 8s ease-in-out infinite;
}

@keyframes throb {
    0%,
    100% {
        transform: scale(0.85);
        opacity: 0.45;
    }
    50% {
        transform: scale(1);
        opacity: 0.75;
    }
}

@keyframes aura {
    0%,
    100% {
        opacity: 0.45;
        transform: scaleX(0.92);
    }
    50% {
        opacity: 0.85;
        transform: scaleX(1.05);
    }
}

@keyframes spotPulse {
    0%,
    100% {
        opacity: 0.35;
        transform: scale(0.9);
    }
    50% {
        opacity: 0.65;
        transform: scale(1.05);
    }
}

@keyframes twinkle {
    0%,
    100% {
        opacity: 0;
        transform: scale(0.8);
    }
    50% {
        opacity: 1;
        transform: scale(1.4);
    }
}

@keyframes wave {
    0% {
        transform: translate(-25%, 0) rotate(-6deg);
    }
    50% {
        transform: translate(120%, -20%) rotate(4deg);
    }
    100% {
        transform: translate(-25%, 0) rotate(-6deg);
    }
}

@keyframes wave-reverse {
    0% {
        transform: translate(25%, 0) rotate(4deg);
    }
    50% {
        transform: translate(-120%, 25%) rotate(-6deg);
    }
    100% {
        transform: translate(25%, 0) rotate(4deg);
    }
}
</style>
