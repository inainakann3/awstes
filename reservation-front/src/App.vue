<script setup>
import { ref } from "vue";

const apiBaseUrl = import.meta.env.VITE_API_BASE_URL;

const getReservationId = ref("r001");
const getResult = ref("");

const form = ref({
  reservationId: "r010",
  userName: "yamada",
  facilityName: "会議室A",
  date: "2026-04-20",
  startTime: "10:00",
  endTime: "11:00",
});

const postResult = ref("");

const fetchReservation = async () => {
  getResult.value = "loading...";

  try {
    const res = await fetch(
      `${apiBaseUrl}/reservations?reservationId=${encodeURIComponent(
        getReservationId.value
      )}`
    );

    const data = await res.json();
    getResult.value = JSON.stringify(data, null, 2);
  } catch (error) {
    getResult.value = String(error);
  }
};

const createReservation = async () => {
  postResult.value = "loading...";

  try {
    const res = await fetch(`${apiBaseUrl}/reservations`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify(form.value),
    });

    const data = await res.json();
    postResult.value = JSON.stringify(data, null, 2);
  } catch (error) {
    postResult.value = String(error);
  }
};
</script>

<template>
  <main style="max-width: 800px; margin: 40px auto; font-family: sans-serif">
    <h1>施設予約デモ</h1>

    <section style="margin-bottom: 32px">
      <h2>予約取得</h2>
      <input v-model="getReservationId" placeholder="reservationId" />
      <button @click="fetchReservation" style="margin-left: 8px">
        取得
      </button>
      <pre>{{ getResult }}</pre>
    </section>

    <section>
      <h2>予約登録</h2>

      <div style="display: grid; gap: 8px; max-width: 400px">
        <input v-model="form.reservationId" placeholder="reservationId" />
        <input v-model="form.userName" placeholder="userName" />
        <input v-model="form.facilityName" placeholder="facilityName" />
        <input v-model="form.date" placeholder="date" />
        <input v-model="form.startTime" placeholder="startTime" />
        <input v-model="form.endTime" placeholder="endTime" />
        <button @click="createReservation">登録</button>
      </div>

      <pre>{{ postResult }}</pre>
    </section>
  </main>
</template>