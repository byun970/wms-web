<script setup lang="ts">
import { ref, computed } from "vue";
import confetti from "canvas-confetti";

interface Stop {
  seq: number;
  locationCode: string;
  sku: string;
  productName: string;
  quantity: number;
  x: number;
  y: number;
}

interface PickingRoute {
  orderId: number;
  status: string;
  totalDistance: number;
  unoptimizedDistance: number;
  stops: Stop[];
}

const route = ref<PickingRoute | null>(null);
const error = ref("");
const step = ref(0);
const current = computed(() => route.value?.stops[step.value]);
const path = computed(() => {
  let x = 0;
  let y = 0;
  let d = "M0 0";
  for (const s of route.value?.stops ?? []) {
    if (s.x !== x) {
      const end = y + s.y <= 11 ? 0 : 11; // 위로 돌까, 아래로 돌까
      d += `V${end * 40}H${s.x * 40}`;
    }
    d += `V${s.y * 40}`;
    x = s.x;
    y = s.y;
  }
  return d;
});

async function post<T>(url: string, body?: unknown): Promise<T> {
  const res = await fetch(url, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: body ? JSON.stringify(body) : undefined,
  });
  const data = await res.json();
  if (!res.ok) throw new Error(data.message);
  return data as T;
}

async function start() {
  error.value = "";
  try {
    const order = await post<{ id: number }>("/api/orders", {
      items: [
        { sku: "SKU-0001", quantity: 1 },
        { sku: "SKU-0007", quantity: 1 },
        { sku: "SKU-0013", quantity: 1 },
        { sku: "SKU-0004", quantity: 1 },
        { sku: "SKU-0010", quantity: 1 },
        { sku: "SKU-0016", quantity: 1 },
        { sku: "SKU-0019", quantity: 1 },
      ],
    });
    route.value = await post<PickingRoute>(`/api/orders/${order.id}/picking`);
    step.value = 0;
  } catch (e) {
    error.value = e instanceof Error ? e.message : "알 수 없는 오류";
  }
}

async function next() {
  if (!route.value) return;
  error.value = "";
  const isLast = step.value === route.value.stops.length - 1;
  try {
    if (isLast) {
      await post(`/api/orders/${route.value.orderId}/picking/complete`);
    }
    step.value++;
    if (isLast) {
      confetti({ particleCount: 150, spread: 80, origin: { y: 0.6 }, disableForReducedMotion: true });
    }
  } catch (e) {
    error.value = e instanceof Error ? e.message : "알 수 없는 오류";
  }
}
</script>

<template>
  <h1>피킹 내비</h1>
  <p v-if="error" class="error">{{ error }}</p>

  <div v-if="route && current" class="guide">
    <div class="bar"><div :style="{ width: (step / route.stops.length) * 100 + '%' }"></div></div>
    <p>{{ step + 1 }} / {{ route.stops.length }}</p>
    <h2>{{ current.locationCode }}</h2>
    <p>
      <b>{{ current.productName }}</b> {{ current.quantity }}개
    </p>
    <button @click="next">집었어요</button>
  </div>

  <div v-if="route && !current" class="done">
    <h2>피킹 완료!</h2>
    <p>
      {{ route.unoptimizedDistance - route.totalDistance }}칸 덜 걸었어요 ({{ route.unoptimizedDistance }} →
      {{ route.totalDistance }})
    </p>
  </div>

  <button v-if="!current" @click="start">{{ route ? "다음 주문 시작" : "샘플 주문으로 피킹 시작" }}</button>

  <div v-if="route">
    <svg viewBox="-30 -30 430 500">
      <rect v-for="a in 4" :key="a" :x="a * 80 + 20" y="20" width="40" height="400" rx="4" fill="#3a4b57" />
      <path :d="path" fill="none" stroke="#ffc91f" stroke-width="5" stroke-linejoin="round" />
      <g v-for="(s, i) in route.stops" :key="s.seq">
        <circle :cx="s.x * 40" :cy="s.y * 40" r="13" :fill="i < step ? '#9aa8b2' : 'white'" />
        <text :x="s.x * 40" :y="s.y * 40 + 5" text-anchor="middle" font-size="14">{{ s.seq }}</text>
      </g>
      <g v-if="current">
        <circle :cx="current.x * 40" :cy="current.y * 40" r="19" fill="#ffc91f" stroke="white" stroke-width="4" />
        <text :x="current.x * 40" :y="current.y * 40 + 6" text-anchor="middle" font-size="17" font-weight="700">
          {{ current.seq }}
        </text>
      </g>
    </svg>
    <ol>
      <li v-for="(s, i) in route.stops" :key="s.seq" :class="{ picked: i < step }">
        <b>{{ s.locationCode }}</b> {{ s.productName }} {{ s.quantity }}개
      </li>
    </ol>
  </div>
</template>
