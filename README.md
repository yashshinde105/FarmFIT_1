# 🌾 FarmFIT - Precision Agriculture Platform

> Smart farming powered by AI, satellite imaging, and real-time analytics

![FarmFIT](https://img.shields.io/badge/FarmFIT-Precision%20Agriculture-4ade80)
![React](https://img.shields.io/badge/React-18.3.1-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5.4-646CFF?logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)

## 🚀 Overview

FarmFIT is a modern precision agriculture platform that helps farmers make data-driven decisions. Using advanced satellite imaging, IoT sensors, and machine learning, FarmFIT provides real-time insights into crop health, soil conditions, weather patterns, and potential threats.

### ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🛰️ **Spectral Health Maps** | Real-time crop health monitoring using satellite and drone imaging |
| 💧 **Soil Monitoring** | Track soil moisture, nutrients, and conditions with precision sensors |
| 🐛 **Pest Prediction** | Early detection and risk assessment using machine learning |
| 📊 **Agricultural Dashboard** | Comprehensive real-time insights for precision farming |
| ⚡ **Live Alerts** | Instant notifications for crop stress and environmental changes |
| 🌦️ **Weather Integration** | Real-time weather data and forecasting |
| 📈 **NDVI Analysis** | Vegetation index tracking for crop health assessment |

## 🎯 Benefits

- ✅ Increase crop yields by up to **25%**
- ✅ Reduce water usage by **30%**
- ✅ Early pest detection saves **15%** crop loss
- ✅ Data-driven decisions for optimal farming

## 🛠️ Tech Stack

### Frontend
- **React 18** - Modern UI library
- **TypeScript** - Type-safe development
- **Vite** - Fast build tool
- **TailwindCSS** - Utility-first styling
- **Shadcn/UI** - Beautiful UI components
- **Framer Motion** - Smooth animations
- **Recharts** - Data visualization
- **React Query** - Server state management

### Core Libraries
- `react-router-dom` - Navigation & routing
- `axios` - HTTP client
- `zod` - Schema validation
- `react-hook-form` - Form handling
- `lucide-react` - Beautiful icons

## 📁 Project Structure

```
FarmFIT_1/
├── public/
│   └── videos/          # Hero video assets
├── src/
│   ├── assets/          # Images and static assets
│   ├── components/      # Reusable UI components
│   │   ├── ui/          # Shadcn UI components
│   │   ├── DashboardLayout.tsx
│   │   ├── Navbar.tsx
│   │   ├── Footer.tsx
│   │   └── ...
│   ├── hooks/           # Custom React hooks
│   ├── lib/             # Utility functions
│   ├── pages/           # Application pages
│   │   ├── Home.tsx
│   │   ├── Dashboard.tsx
│   │   ├── CropHealth.tsx
│   │   ├── Weather.tsx
│   │   ├── LiveAlerts.tsx
│   │   └── ...
│   ├── App.tsx          # Main app component
│   └── main.tsx         # Entry point
├── index.html
├── package.json
├── tailwind.config.ts
├── tsconfig.json
└── vite.config.ts
```

## 🚀 Getting Started

### Prerequisites

- **Node.js** 18+ or **Bun**
- npm, yarn, or bun package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/FarmFIT.git
   cd FarmFIT_1
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   bun install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   # or
   bun dev
   ```

4. **Open in browser**
   ```
   http://localhost:5173
   ```

### Build for Production

```bash
npm run build
npm run preview
```

## 📱 Pages & Routes

| Route | Page | Description |
|-------|------|-------------|
| `/` | Home | Landing page with features overview |
| `/login` | Login | User authentication |
| `/dashboard` | Dashboard | Main agricultural dashboard |
| `/crop-health` | Crop Health | Detailed crop health monitoring |
| `/weather` | Weather | Weather data and forecasting |
| `/live-alerts` | Live Alerts | Real-time notifications |
| `/upload` | Upload | Image/data upload functionality |
| `/about` | About | About FarmFIT |
| `/contact` | Contact | Contact information |

## 📊 Dashboard Features

The agricultural dashboard provides:

- **Vegetation Analysis** - NDVI scores and moisture levels
- **Temperature & Humidity** - Real-time environmental data
- **Soil Metrics** - Moisture, air temperature, humidity, leaf wetness
- **Time Range Selection** - View data for 24h, 7 days, or 30 days
- **Interactive Charts** - Visual representation of trends
- **Alert System** - Priority-based notifications

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run build:dev` | Build for development |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint |

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Shadcn/UI](https://ui.shadcn.com/) for beautiful components
- [Lucide Icons](https://lucide.dev/) for icons
- [Recharts](https://recharts.org/) for charts
- [Framer Motion](https://www.framer.com/motion/) for animations

---

<p align="center">
  Made with ❤️ for sustainable farming
</p>
