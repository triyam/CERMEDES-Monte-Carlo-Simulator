# CERMEDES Monte-Carlo Simulator

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=flat-square)](https://triyam.github.io/CERMEDES-Monte-Carlo-Simulator/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

A sophisticated Monte Carlo financial simulation tool for evaluating subscription-based business models. Built with modern web technologies including Tailwind CSS and Chart.js for an interactive and responsive user experience.

![CERMEDES Simulator Screenshot](https://img.shields.io/badge/Screenshot-Coming%20Soon-lightgrey?style=flat-square)

## 🚀 Features

### 📊 Monte Carlo Simulation
- **Stochastic Modeling**: Uses triangular distributions for realistic business uncertainty
- **Configurable Parameters**: Adjust subscription pricing, costs, and market variables
- **Multiple Scenarios**: Run 100 to 10,000 simulation iterations
- **Risk Assessment**: Calculate probability of positive NPV and EBITDA

### 💼 Financial Metrics
- **Net Present Value (NPV)**: Discounted cash flow analysis over 36 months
- **EBITDA Projections**: Earnings before interest, taxes, depreciation, and amortization
- **Percentile Analysis**: 5th, 50th (median), and 95th percentile results
- **Real-time Calculations**: Instant updates with parameter changes

### 🎨 Modern UI/UX
- **Responsive Design**: Built with Tailwind CSS for all device sizes
- **Interactive Charts**: Dynamic histogram visualization using Chart.js
- **Real-time Progress**: Live progress bars during simulation execution
- **Professional Layout**: Clean, modern interface with CERMEDES branding

### ⚡ Performance Features
- **Asynchronous Processing**: Non-blocking UI during long simulations
- **Batch Processing**: Efficient handling of large simulation runs
- **Progress Tracking**: Visual feedback with completion percentages
- **Dynamic Loading States**: Animated indicators and smooth transitions

## 🛠️ Technical Stack

- **Frontend**: HTML5, JavaScript (ES6+), CSS3
- **Styling**: Tailwind CSS 3.x
- **Charts**: Chart.js 4.x
- **Icons**: Heroicons (via Tailwind)
- **Deployment**: GitHub Pages

## 📈 Business Model Parameters

### Core Variables
| Parameter | Description | Range | Default |
|-----------|-------------|-------|---------|
| **Baseline Subscriptions** | Initial subscriber count for Year 1 | 500 - 50,000 | 5,000 |
| **Monthly Price** | Subscription price per user per month | €20 - €200 | €69 |
| **COGS Ratio** | Cost of Goods Sold as fraction of revenue | 0.2 - 0.6 | 0.37 |
| **Fixed OPEX** | Annual operational expenses | €50k - €1M | €400k |
| **Investment** | Up-front capital investment | €100k - €5M | €1.5M |
| **Discount Rate** | Annual discount rate for NPV calculation | 1% - 20% | 8% |

### Stochastic Variables
The simulator uses **triangular distributions** for key uncertainty factors:

- **Uptake Factor**: Market adoption rate (0.8, 1.0, 1.2)
- **Churn Rate**: Monthly customer attrition (3%, 4%, 6%)
- **Cost Adjustment**: Variability in cost structure (-15%, 0%, +10%)

## 🎯 Use Cases

### 📊 Financial Planning
- **Investment Analysis**: Evaluate ROI for subscription business ventures
- **Risk Assessment**: Understand probability distributions of financial outcomes
- **Scenario Planning**: Compare different pricing and cost structures
- **Due Diligence**: Support investment decisions with quantitative analysis

### 🏢 Business Strategy
- **Pricing Optimization**: Test different subscription price points
- **Market Entry**: Assess financial viability of new markets
- **Resource Planning**: Determine optimal investment levels
- **Performance Benchmarking**: Set realistic financial targets

## 🚀 Getting Started

### Online Access
Visit the live demo: **[https://triyam.github.io/CERMEDES-Monte-Carlo-Simulator/](https://triyam.github.io/CERMEDES-Monte-Carlo-Simulator/)**

### Local Development
1. **Clone the repository**
   ```bash
   git clone https://github.com/triyam/CERMEDES-Monte-Carlo-Simulator.git
   cd CERMEDES-Monte-Carlo-Simulator
   ```

2. **Open in browser**
   ```bash
   # Option 1: Direct file access
   open index.html
   
   # Option 2: Local server (recommended)
   python -m http.server 8000
   # Then visit http://localhost:8000
   ```

3. **Start simulating!**
   - Adjust the parameters in the left panel
   - Click "Run Simulation" to see results
   - View the distribution chart and risk metrics

## 📊 Understanding Results

### NPV (Net Present Value)
- **Positive NPV**: Investment is financially attractive
- **Negative NPV**: Investment may not meet return requirements
- **Distribution**: Shows range of possible outcomes

### EBITDA Analysis
- **Total 36-month EBITDA**: Operational profitability measure
- **Excludes**: Interest, taxes, depreciation, amortization
- **Risk Metrics**: Probability of positive operational cash flow

### Percentile Interpretation
- **5th Percentile**: Pessimistic scenario (worst-case within reason)
- **50th Percentile**: Expected outcome (median result)
- **95th Percentile**: Optimistic scenario (best-case within reason)

## 🔧 Customization

### Modifying Parameters
Edit the default values in the HTML file:
```javascript
// Example: Change default subscription price
<input type="number" id="asp" value="99" min="20" max="200">
```

### Styling Customization
The app uses Tailwind CSS utility classes. Key customization points:
```javascript
// Custom color scheme
tailwind.config = {
  theme: {
    extend: {
      colors: {
        'cermedes-red': '#d73527',  // Primary brand color
        'cermedes-light': '#f5f5f5' // Background accent
      }
    }
  }
}
```

### Algorithm Modifications
Core simulation logic is in the `runSimulation()` function:
- Adjust distribution parameters
- Modify financial formulas
- Add new stochastic variables

## 📁 Project Structure

```
CERMEDES-Monte-Carlo-Simulator/
├── index.html          # Main application file
├── cermedes.html       # Alternative filename
├── README.md           # This documentation
└── .git/              # Git repository data
```

## 🤝 Contributing

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Commit changes**: `git commit -m 'Add amazing feature'`
4. **Push to branch**: `git push origin feature/amazing-feature`
5. **Open a Pull Request**

### Development Guidelines
- Follow existing code style and structure
- Test thoroughly with different parameter combinations
- Ensure responsive design works on all devices
- Document any new features or parameter changes

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🎯 Roadmap

### Upcoming Features
- [ ] **Export Functionality**: Download results as PDF/Excel
- [ ] **Scenario Comparison**: Side-by-side analysis of different parameters
- [ ] **Advanced Distributions**: Support for normal, lognormal distributions
- [ ] **Sensitivity Analysis**: Parameter impact visualization
- [ ] **Historical Data Import**: Load real market data for calibration
- [ ] **Multi-period Analysis**: Extend beyond 36-month horizon

### Technical Improvements
- [ ] **Progressive Web App**: Offline functionality
- [ ] **API Integration**: Real-time market data feeds
- [ ] **Advanced Charts**: Interactive 3D visualizations
- [ ] **Performance Optimization**: Web Workers for large simulations

## 📞 Support & Contact

- **Issues**: [GitHub Issues](https://github.com/triyam/CERMEDES-Monte-Carlo-Simulator/issues)
- **Discussions**: [GitHub Discussions](https://github.com/triyam/CERMEDES-Monte-Carlo-Simulator/discussions)
- **Email**: [Your Email Here]

## 📊 Screenshots

*Screenshots will be added once the GitHub Pages deployment is confirmed working.*

---

**Built with ❤️ for financial modeling and business analysis**

*CERMEDES Monte-Carlo Simulator - Making financial uncertainty more predictable through advanced simulation techniques.*
