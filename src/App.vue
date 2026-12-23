<script setup lang="ts">
import { ref, computed } from "vue";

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
  } catch (e) {
    error.value = e instanceof Error ? e.message : "알 수 없는 오류";
  }
}
</script>

<template>
  <h1>피킹 내비</h1>
  <button @click="start">샘플 주문으로 피킹 시작</button>
  <p v-if="error">{{ error }}</p>
  <div v-if="route">
    <p>이동 거리 {{ route.totalDistance }} (최적화 전 {{ route.unoptimizedDistance }})</p>
    <svg viewBox="-30 -30 430 480" style="max-width: 500px; background: #1e2a33">
      <rect v-for="a in 4" :key="a" :x="a * 80 + 20" y="20" width="40" height="400" fill="#3a4b57" />
      <path :d="path" fill="none" stroke="#ffc91f" stroke-width="5" />
      <g v-for="s in route.stops" :key="s.seq">
        <circle :cx="s.x * 40" :cy="s.y * 40" r="13" fill="white" />
        <text :x="s.x * 40" :y="s.y * 40 + 5" text-anchor="middle" font-size="14">{{ s.seq }}</text>
      </g>
    </svg>
    <ol>
      <li v-for="stop in route.stops" :key="stop.seq">
        <b>{{ stop.locationCode }}</b> {{ stop.productName }} {{ stop.quantity }}개
      </li>
    </ol>
  </div>
</template>
