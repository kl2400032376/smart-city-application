# smart-city-application
import React, { useEffect, useState } from "react";
}


function randomizeSensor(s) {
// mutate some numeric sensors
const copy = { ...s };
if (s.type === 'AQI') {
copy.value = Math.max(10, copy.value + Math.round((Math.random() - 0.5) * 6));
}
if (s.type === 'Noise') {
copy.value = Math.max(35, copy.value + Math.round((Math.random() - 0.5) * 8));
}
if (s.type === 'Energy') {
copy.value = Math.max(100, copy.value + Math.round((Math.random() - 0.5) * 30));
}
if (s.type === 'FillLevel') {
copy.value = Math.max(10, Math.min(100, copy.value + Math.round((Math.random() - 0.3) * 10)));
}
// randomly flag a sensor degraded
copy.status = Math.random() > 0.96 ? 'degraded' : 'ok';
return copy;
}


function getInitialEnergySeries() {
const base = 280;
const arr = [];
for (let i = 0; i < 24; i++) {
arr.push({ time: i + 1, value: Math.round(base + Math.sin(i / 3) * 30 + (Math.random() - 0.5) * 18) });
}
return arr;
}


function getInitialAlerts() {
return [
{ id: Date.now() - 1000000, level: 'warning', message: 'High noise levels near Market street.' },
{ id: Date.now() - 3600000, level: 'info', message: 'Scheduled maintenance: Grid B at 02:00 AM.' },
];
}


function getAvgAQI(sensors) {
const aqi = sensors.filter((s) => s.type === 'AQI');
if (!aqi.length) return '—';
const sum = aqi.reduce((acc, x) => acc + x.value, 0);
return Math.round(sum / aqi.length);
}


function capitalize(s) { return s ? s[0].toUpperCase() + s.slice(1) : s; }


function randomAlertLevel() {
const r = Math.random();
if (r > 0.92) return 'critical';
if (r > 0.7) return 'warning';
return 'info';
}


function randomAlertMessage() {
const pool = [
'Sensor disconnected in Sector 7.',
'Unusual traffic spike on National Avenue.',
'Energy demand exceeding threshold in Grid C.',
'Waste bin overflow reported at Central Park.',
'Air-quality spike near Industrial Zone.'
];
return pool[Math.floor(Math.random() * pool.length)];
}
