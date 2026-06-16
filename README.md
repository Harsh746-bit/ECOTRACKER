# 🌍 EcoTracker - AI-Enhanced Carbon Footprint Platform

A modern, full-stack web application for tracking and reducing carbon footprints with AI-powered insights, gamification, and stunning animations.

## ✨ Features

### 🎯 Core Features
- **AI Chatbot (EcoBot)**: Personalized sustainability coaching with voice input
- **Carbon Calculator**: Multi-step interactive footprint calculation
- **Real-time Analytics**: Beautiful charts and progress tracking
- **Gamification**: Eco-points, levels, and challenges
- **Dark/Light Mode**: Animated theme switching

### 🚀 Advanced Features
- **3D Animated Globe**: GSAP-powered hero section
- **Glassmorphism UI**: Modern, futuristic design
- **Particle Background**: Dynamic floating particles
- **Scroll Animations**: Smooth GSAP scroll triggers
- **Voice Input**: Speech recognition for AI chat
- **Payment Integration**: Stripe for carbon offsetting

### 🤖 AI Integration
- **OpenAI GPT-3.5**: Intelligent eco-coaching
- **Personalized Tips**: Based on user footprint data
- **Smart Analysis**: AI-powered footprint insights
- **Context Awareness**: Remembers conversation history

## 🛠️ Tech Stack

### Frontend
- **React 18** - Modern UI framework
- **TailwindCSS** - Utility-first styling
- **Framer Motion** - Smooth animations
- **GSAP** - Advanced animations
- **Recharts** - Data visualization
- **Axios** - API communication

### Backend
- **Node.js** - Runtime environment
- **Express** - Web framework
- **MongoDB** - Database
- **OpenAI API** - AI integration
- **Stripe** - Payment processing
- **JWT** - Authentication

## 🚀 Quick Start

### Prerequisites
- Node.js 16+
- MongoDB
- OpenAI API key
- Stripe account (optional)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ecotracker
   ```

2. **Install dependencies**
   ```bash
   npm run install-all
   ```

3. **Environment Setup**
   ```bash
   # Copy environment files
   cp server/.env.example server/.env
   
   # Edit server/.env with your credentials:
   # - MongoDB connection string
   # - OpenAI API key
   # - Stripe keys (optional)
   # - JWT secret
   ```

4. **Start Development**
   ```bash
   npm run dev
   ```

   This starts both frontend (http://localhost:3000) and backend (https://ecotracker-backend-pwrq.onrender.com
   :5000)

## 📁 Project Structure

```
ecotracker/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/     # Reusable components
│   │   │   ├── AIChat.js   # AI chatbot component
│   │   │   ├── Navbar.js   # Navigation with animations
│   │   │   └── ParticleBackground.js
│   │   ├── pages/          # Page components
│   │   │   ├── Home.js     # 3D globe hero section
│   │   │   ├── Calculator.js # Multi-step calculator
│   │   │   └── Tips.js     # AI-powered tips
│   │   ├── context/        # React contexts
│   │   └── styles/         # CSS and animations
├── server/                 # Node.js backend
│   ├── controllers/        # Business logic
│   │   └── aiController.js # OpenAI integration
│   ├── models/            # MongoDB schemas
│   │   ├── User.js        # User with gamification
│   │   ├── CarbonFootprint.js
│   │   └── ChatHistory.js
│   ├── routes/            # API endpoints
│   └── middleware/        # Auth, validation, etc.
└── shared/                # Shared utilities
```

## 🎨 Design System

### Colors
- **Primary**: Emerald green (#10b981)
- **Neon**: Bright green (#00ff88)
- **Accent**: Cyan blue (#00d4ff)
- **Background**: Dark slate gradients

### Animations
- **Framer Motion**: Page transitions, hover effects
- **GSAP**: Scroll triggers, complex animations
- **CSS**: Glassmorphism, neon glows, particles

## 🤖 AI Features

### EcoBot Capabilities
- Sustainability advice and tips
- Carbon footprint analysis
- Motivational coaching
- Challenge suggestions
- Voice interaction support

### Personalization
- User footprint history analysis
- Customized recommendations
- Progress tracking
- Achievement celebrations

## 🎮 Gamification

### Point System
- **Calculator Use**: 10 points
- **Challenge Completion**: 50-200 points
- **Daily Check-in**: 5 points
- **Footprint Improvement**: Bonus points

### Levels & Rewards
- Level up every 100 points
- Unlock new challenges
- Earn eco-badges
- Access premium features

## 🔐 Security Features

- JWT authentication
- Password hashing (bcrypt)
- Rate limiting
- Input validation
- CORS protection
- Helmet security headers

## 📊 Analytics & Insights

### User Dashboard
- Footprint trends over time
- Category breakdowns
- Comparison to averages
- Achievement progress

### AI Analysis
- Personalized improvement areas
- Impact predictions
- Goal recommendations
- Success celebrations

## 🌱 Environmental Impact

### Carbon Offsetting
- Verified green projects
- Tree planting initiatives
- Renewable energy support
- Cleanup programs

### Real Impact Tracking
- CO₂ tons saved
- Trees planted equivalent
- Energy saved
- Community impact

## 🚀 Deployment

### Frontend (Vercel/Netlify)
```bash
cd client
npm run build
# Deploy build folder
```

### Backend (Heroku/Railway/AWS)
```bash
cd server
# Set environment variables
# Deploy with your preferred platform
```

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- OpenAI for GPT-3.5 integration
- Framer Motion for smooth animations
- TailwindCSS for beautiful styling
- The open-source community

---

**Built with 💚 for a sustainable future**

For questions or support, please open an issue or contact the development team.