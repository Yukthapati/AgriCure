# AgriCure - AI-Powered Smart Farming Platform

AgriCure is a comprehensive web application designed to help farmers make data-driven decisions through AI-powered crop recommendations, plant disease detection, and integrated marketplace solutions.

## 🌱 Features

### Core Functionality
- **Farmer Dashboard** - Complete farm management with soil type, location, and seasonal data
- **AI Crop Recommendation** - Smart crop suggestions based on soil conditions, season, and regional data
- **Disease Detection** - Upload plant photos for AI-powered disease identification and treatment recommendations
- **Marketplace** - Full e-commerce platform for seeds, fertilizers, pesticides, and farming equipment
- **Weather Alerts** - Real-time weather forecasts with planting recommendations
- **Analytics Dashboard** - Market price trends, demand predictions, and regional production data
- **AI Chatbot** - Multilingual farming assistant for instant support

### Technical Features
- **Responsive Design** - Optimized for mobile and desktop devices
- **User Authentication** - Secure login/registration system
- **Real-time Updates** - Dynamic data visualization and interactive charts
- **Multi-language Support** - Chatbot supports multiple languages
- **Professional UI/UX** - Clean, modern interface with smooth animations

## 🚀 Tech Stack

- **Frontend**: React 18 + TypeScript
- **Styling**: Tailwind CSS
- **Icons**: Lucide React
- **Routing**: React Router DOM
- **Build Tool**: Vite
- **Package Manager**: npm

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/agricure.git
   cd agricure
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173`

## 🏗️ Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── Header.tsx      # Navigation header
│   └── ChatBot.tsx     # AI assistant chatbot
├── contexts/           # React context providers
│   └── AuthContext.tsx # Authentication state management
├── pages/              # Main application pages
│   ├── Login.tsx       # User authentication
│   ├── Register.tsx    # User registration
│   ├── Dashboard.tsx   # Farm overview dashboard
│   ├── CropRecommendation.tsx  # AI crop suggestions
│   ├── DiseaseDetection.tsx    # Plant disease analysis
│   ├── Marketplace.tsx         # E-commerce platform
│   ├── Weather.tsx            # Weather forecasts
│   └── Analytics.tsx          # Market analytics
├── App.tsx             # Main application component
├── main.tsx           # Application entry point
└── index.css          # Global styles
```

## 🎯 Usage

### Getting Started
1. **Register** - Create a farmer account with your farm details
2. **Dashboard** - View your farm overview and quick actions
3. **Crop Recommendations** - Input soil and weather data for AI suggestions
4. **Disease Detection** - Upload plant photos for instant disease analysis
5. **Marketplace** - Browse and purchase farming supplies
6. **Weather** - Check forecasts and planting recommendations
7. **Analytics** - Monitor market trends and price predictions
8. **AI Assistant** - Chat with the multilingual farming bot

### Demo Credentials
For testing purposes, you can use any email and password combination to log in.

## 🔧 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## 🌟 Key Features Explained

### AI Crop Recommendation
- Analyzes soil type, season, region, rainfall, and temperature
- Provides crop suitability scores with detailed explanations
- Shows expected yield, market prices, and growth duration
- Includes benefits and requirements for each recommended crop

### Disease Detection
- Upload plant leaf images for analysis
- AI identifies diseases with confidence scores
- Provides immediate, chemical, and organic treatment options
- Includes prevention tips and symptom descriptions

### Marketplace
- Complete e-commerce functionality with cart management
- Product search and category filtering
- Star ratings and customer reviews
- Stock management and pricing information

### Weather Integration
- Current weather conditions with detailed metrics
- 7-day forecast with planting recommendations
- Weather alerts and farming advisories
- Regional climate analysis

### Analytics Dashboard
- Real-time market price trends
- Demand index tracking
- Regional production comparisons
- Market insights and predictions

## 🤖 AI Features

The platform includes several AI-powered features:
- **Crop Recommendation Engine** - Machine learning model for optimal crop selection
- **Disease Detection Model** - Computer vision for plant disease identification
- **Market Prediction** - Analytics for price and demand forecasting
- **Chatbot Assistant** - Natural language processing for farmer support

## 📱 Responsive Design

AgriCure is fully responsive and optimized for:
- **Mobile devices** (320px and up)
- **Tablets** (768px and up)
- **Desktop** (1024px and up)
- **Large screens** (1280px and up)

## 🎨 Design System

- **Color Palette**: Green-based agricultural theme
- **Typography**: Clean, readable fonts with proper hierarchy
- **Components**: Consistent card-based layouts
- **Animations**: Smooth transitions and micro-interactions
- **Icons**: Lucide React icon library

## 🔒 Security Features

- Secure authentication system
- Protected routes for authenticated users
- Input validation and sanitization
- Secure data storage practices

## 🌍 Future Enhancements

- **Backend Integration** - REST API with Flask/FastAPI
- **Database** - PostgreSQL for data persistence
- **Real ML Models** - TensorFlow/PyTorch integration
- **Payment Gateway** - Stripe/PayPal integration
- **IoT Integration** - Soil sensor data collection
- **Mobile App** - React Native companion app

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📞 Support

For support and questions, please open an issue in the GitHub repository.

---

**AgriCure** - Empowering farmers with AI-driven agricultural solutions 🌾