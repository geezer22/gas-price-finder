# Gas Price Finder ⛽

Find the cheapest gas stations within 25 miles of your location and save money on every fill-up. A practical web application that helps you track local gas prices, compare costs, and optimize your fuel spending.

## ✨ Key Features

- **Location-Based Search**
  - GPS location detection for accurate results
  - Manual location entry option
  - Distance-based filtering (up to 25+ miles)
  - Real-time location display

- **Smart Price Tracking**
  - Add local gas stations with current prices
  - Multiple fuel types (Regular, Mid-Grade, Premium, Diesel)
  - Price update functionality with timestamps
  - Automatic cheapest station highlighting

- **Money-Saving Tools**
  - Potential savings calculator per fill-up
  - Price comparison across all tracked stations
  - Best value recommendations
  - Savings statistics and analytics

- **Favorites & Organization**
  - Mark frequently used stations as favorites
  - Smart sorting options (price, distance, savings)
  - Filter by fuel type and maximum distance
  - Recently added stations quick view

- **User-Friendly Design**
  - Mobile-responsive interface (perfect for in-car use)
  - Intuitive one-click actions
  - Clean, professional appearance
  - Fast loading and offline storage

## 🚗 Perfect For

**Daily Commuters**: Track stations along your route and find the best deals

**Budget-Conscious Drivers**: Maximize fuel savings with price comparisons

**Road Trip Planning**: Scout ahead for cheapest gas on your route

**Fleet Managers**: Monitor fuel costs across multiple locations

**Anyone Who Drives**: Simple tool that pays for itself in savings

## 🖼️ What You'll See

The application features a clean, mobile-friendly design with:
- Green road-themed color scheme (professional and unique)
- Easy-to-read gas price displays with large fonts
- Quick-action buttons for favorites, updates, and directions
- Real-time statistics dashboard
- Location-aware interface

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/gas-price-finder.git
   cd gas-price-finder
   ```

2. **Open the application**
   - Simply open `index.html` in your web browser
   - Or use a local server:
   ```bash
   python -m http.server 8000
   # Visit http://localhost:8000
   ```

3. **Set your location**
   - Click "Use My Location" for GPS detection
   - Or manually enter your city/zip code

4. **Add gas stations**
   - Enter station name and current price
   - Add address for directions functionality
   - Select fuel type and distance

5. **Start saving money!**
   - Use filters to find cheapest options
   - Mark favorites for quick access
   - Update prices to keep data current

## 💡 Usage Tips

### Adding Your First Station
1. Visit a local gas station and note the price
2. Enter station name (e.g., "Shell Main St")
3. Input current price per gallon
4. Add address for GPS directions
5. Estimate distance from your home/work

### Maximizing Savings
1. **Update Regularly**: Keep prices current for best results
2. **Use Filters**: Sort by lowest price to find deals
3. **Check Favorites**: Quick access to your go-to stations
4. **Consider Distance**: Factor in driving costs vs. savings
5. **Track Patterns**: Notice which stations consistently offer better prices

### Mobile Usage
- **Bookmark** the page for quick car access
- **Use GPS** location for accurate distance calculations
- **Quick Updates**: Easy price updates while at stations

## 🛠️ Technical Details

### Built With
- **HTML5**: Semantic markup and modern structure
- **CSS3**: Grid and Flexbox layouts, custom animations
- **Vanilla JavaScript**: Clean, efficient, no dependencies
- **LocalStorage API**: Persistent data storage
- **Geolocation API**: GPS location detection
- **Google Maps Integration**: Directions functionality

### Browser Support
- Chrome 60+ (recommended)
- Firefox 55+
- Safari 12+
- Edge 79+
- Mobile browsers (iOS Safari, Chrome Mobile)

### Performance Features
- Lightweight (< 60KB total)
- Fast loading and rendering
- Offline data persistence
- Responsive design for all screen sizes
- Touch-friendly interface

## 🎨 Design Philosophy

### Color Scheme
- **Primary**: Road green gradient (#2d5016 → #3d6b1a)
- **Accents**: Natural earth tones and high-contrast alerts
- **Background**: Clean whites with subtle road-pattern texture
- **Mobile-First**: Designed for phone use while driving

### User Experience
- **One-Handed Operation**: Large touch targets for mobile
- **Quick Actions**: Minimal clicks to complete tasks  
- **Clear Information**: Easy-to-read prices and distances
- **Intuitive Navigation**: Familiar interface patterns

## 💰 Real-World Impact

### Savings Example
With a 15-gallon tank and $0.20/gallon price difference:
- **Per Fill-up**: $3.00 saved
- **Weekly** (1 fill-up): $156/year saved
- **Heavy Driver** (2 fill-ups): $312/year saved

### Time Investment vs. Returns
- **Setup Time**: 5 minutes
- **Daily Use**: 30 seconds to check prices
- **ROI**: Pays for itself with first use

## 📊 Data Structure

### Station Information
```javascript
{
  id: "unique-identifier",
  name: "Station Name",
  price: 3.45,
  fuelType: "regular|mid|premium|diesel",
  address: "123 Main Street",
  distance: 2.3,
  createdAt: "2024-01-15T10:30:00Z",
  updatedAt: "2024-01-15T14:20:00Z"
}
```

### Local Storage Keys
- `gas_stations`: Array of all tracked stations
- `user_location`: Current user location string
- `favorite_stations`: Array of favorite station IDs

## 🔮 Future Enhancements

Potential features for future versions:
- [ ] **Real-time API integration** with GasBuddy or similar
- [ ] **Route optimization** for multiple stops
- [ ] **Price alerts** via notifications
- [ ] **Historical price tracking** and trends
- [ ] **Social features** for sharing deals
- [ ] **Rewards program integration**
- [ ] **Fleet management** tools
- [ ] **Fuel efficiency tracking**
- [ ] **Carbon footprint calculator**
- [ ] **Integration with navigation apps**

## 🤝 Contributing

This is designed as a personal portfolio project, but suggestions are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📱 Mobile App Potential

This web application is designed with mobile-app-like functionality and could easily be converted to:
- **Progressive Web App (PWA)** with offline capabilities
- **Native mobile apps** using frameworks like Cordova
- **Desktop applications** using Electron

## 🌍 Environmental Impact

By helping users find efficient routes to cheaper gas:
- **Reduces unnecessary driving** for fuel searches
- **Optimizes trip planning** to minimize fuel consumption
- **Promotes awareness** of fuel usage patterns

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🔗 Links

- [Live Demo](https://yourusername.github.io/gas-price-finder/)
- [Report Issues](https://github.com/yourusername/gas-price-finder/issues)
- [Request Features](https://github.com/yourusername/gas-price-finder/discussions)

## 🙏 Acknowledgments

- Inspired by the need for practical, money-saving tools
- Designed with real-world usability in mind
- Built for anyone who wants to save money on gas

---

**Start saving money on gas today! Every penny counts at the pump.** ⛽💰