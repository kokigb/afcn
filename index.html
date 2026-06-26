const CACHE_NAME = 'afcn-v1';
const ASSETS = [
  './',
  './index.html',
  './manifest.json',
  './icons/icon-192.png',
  './icons/icon-512.png',
  './icons/cultural_palmeira.png',
  './icons/resbalon.png',
  './icons/mauricio_wainer.png',
  './icons/franja_juvenil.png',
  './icons/los_pumas.png',
  './icons/sporting.png',
  './icons/union_cultural.png',
  './icons/villa_resbalon.png',
  './icons/barcelona.png',
  './icons/islas_canarias.png'
];

self.addEventListener('install', e => {
  e.waitUntil(
    caches.open(CACHE_NAME).then(cache => cache.addAll(ASSETS)).then(() => self.skipWaiting())
  );
});

self.addEventListener('activate', e => {
  e.waitUntil(
    caches.keys().then(keys =>
      Promise.all(keys.filter(k => k !== CACHE_NAME).map(k => caches.delete(k)))
    ).then(() => self.clients.claim())
  );
});

self.addEventListener('fetch', e => {
  e.respondWith(
    caches.match(e.request).then(cached => cached || fetch(e.request).catch(() => caches.match('./index.html')))
  );
});
