<script setup lang="ts">
import { ref } from "vue";

interface Stop {
  seq: number;
  locationCode: string;
  sku: string;
  productName: string;
  quantity: number;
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
        { sku: "SKU-0007", quantity: 2 },
        { sku: "SKU-0013", quantity: 1 },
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
    <ol>
      <li v-for="stop in route.stops" :key="stop.seq">
        <b>{{ stop.locationCode }}</b> {{ stop.productName }} {{ stop.quantity }}개
      </li>
    </ol>
  </div>
</template>
