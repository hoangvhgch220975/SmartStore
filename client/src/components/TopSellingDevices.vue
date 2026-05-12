<template>
    <div class="top-selling-wrapper">
      <h2 class="section-title">🔥 Top selling devices</h2>
  
      <div v-if="loading" class="loading">Loading...</div>
  
      <div v-else class="device-list-scroll">
        <div class="device-grid">
          <div v-for="device in topDevices" :key="device._id" class="device-card">
            <!-- Product image -->
            <div class="device-image-box">
              <img :src="getImageSrc(device.image)" alt="Device" class="device-image" />
            </div>
  
            <!-- Product infor -->
            <div class="device-info">
              <h3 class="device-name">{{ device.name || 'Không có tên' }}</h3>
              <div class="device-price">${{ device.price }}</div>
              <p class="device-sold">Sold: {{ device.salteCount ?? 0 }}</p>
              <div class="device-rating">⭐⭐⭐⭐⭐</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </template>
  
  <script setup>
  import { ref, onMounted } from 'vue'
  import { getTopSellingDevices } from '@/api/DeviceAPI'
  
  const topDevices = ref([])
  const loading = ref(true)
  
  onMounted(async () => {
    try {
      const data = await getTopSellingDevices()
      topDevices.value = data
    } catch (error) {
      console.error('❌ Error loading top devices:', error)
    } finally {
      loading.value = false
    }
  })
  

  
  const getImageSrc = (imagePath) => {
    if (!imagePath || imagePath === '') {
      return 'https://via.placeholder.com/120x120?text=No+Image'
    }
  
    if (imagePath.startsWith('http')) {
      return imagePath
    }
  
    try {
      return require(`@/assets/imagedevice/${imagePath}`)
    } catch (e) {
      return `http://localhost:3333/uploads/${imagePath}`
    }
  }
  </script>
  
  <style scoped>
  .top-selling-wrapper {
    padding: 24px;
    background-color: #fff;
    border-radius: 12px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
  }
  
  .section-title {
    font-size: 24px;
    font-weight: bold;
    margin-bottom: 24px;
    color: #333;
  }
  
  .loading {
    color: #888;
    font-size: 14px;
  }
  
  .device-list-scroll {
    overflow-x: auto;
  }
  
  .device-grid {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 16px;
    min-width: 1000px;
  }
  
  .device-card {
    border: 1px solid #ddd;
    border-radius: 10px;
    background-color: #fff;
    overflow: hidden;
    transition: box-shadow 0.2s ease;
    cursor: pointer;
    display: flex;
    flex-direction: column;
  }
  
  .device-card:hover {
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
  }
  
  .device-image-box {
    height: 160px;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 10px;
  }
  
  .device-image {
    max-width: 90%;
    max-height: 100%;
    object-fit: contain;
    border-radius: 6px;
    transition: transform 0.2s ease;
  }
  
  .device-card:hover .device-image {
    transform: scale(1.05);
  }
  
  .device-info {
    padding: 12px;
    font-size: 14px;
    color: #444;
  }
  
  .device-name {
    font-weight: 600;
    margin-bottom: 6px;
    height: 2.8rem;
    overflow: hidden;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
  }
  
  .device-price {
    color: #d62828;
    font-weight: bold;
    font-size: 16px;
    margin-bottom: 4px;
  }
  
  .device-sold {
    font-size: 12px;
    color: #888;
    margin-bottom: 2px;
  }
  
  .device-rating {
    font-size: 12px;
    color: #fbbf24;
  }
  </style>
  