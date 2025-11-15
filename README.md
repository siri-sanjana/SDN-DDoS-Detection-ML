# 🔒 DDoS Detection and Mitigation Using Machine Learning in SDN

A sophisticated real-time DDoS detection and mitigation system that leverages Software-Defined Networking (SDN), Mininet simulation, and machine learning to protect network infrastructure against distributed denial-of-service attacks.

## 🌟 About the Project

This project implements an intelligent cybersecurity framework that combines the flexibility of SDN with the power of machine learning to automatically detect and mitigate DDoS attacks in real-time. Unlike traditional detection-only systems, this solution provides immediate automated response capabilities.

## 👨‍💻 Author

**Siri Sanjana S** – [@siri-sanjana](https://github.com/siri-sanjana)  
📧 sirisanjana.singareddy@gmail.com

## 🎯 Key Features

- **🚀 Real-time Detection** - Sub-second attack identification using ML models
- **🛡️ Automated Mitigation** - Instant response through SDN controller actions
- **🧠 Machine Learning** - Random Forest and SVM classifiers with 99.88% accuracy
- **📊 Flow-based Analysis** - 22 network flow features for comprehensive threat detection
- **⚡ SDN Integration** - Seamless integration with RYU controller and OpenFlow
- **🔧 Scalable Architecture** - Designed for enterprise network environments

## 🛠️ Technical Architecture

### Core Components
- **SDN Controller**: RYU Framework for network programmability
- **Network Simulation**: Mininet for realistic network topology testing
- **ML Models**: Random Forest and Support Vector Machine classifiers
- **Traffic Analysis**: Real-time flow statistics extraction and processing

### Detection Methodology
1. **Flow Statistics Collection** - Extract 22 network flow features
2. **Real-time Processing** - Normalize and preprocess traffic data
3. **ML Classification** - Predict attack probability using trained models
4. **Automated Response** - Deploy countermeasures via SDN controller

## 📊 Performance Metrics

| Metric | Random Forest | SVM |
|--------|---------------|-----|
| **Accuracy** | 99.88% | 98.50% |
| **Precision** | High | Moderate |
| **False Positive Rate** | Very Low | Higher |
| **Scalability** | Excellent | Limited |
| **Response Time** | <1 second | <2 seconds |

## 🚀 Implementation Details

### Network Simulation
- **Mininet Environment**: Simulated SDN topology with multiple switches and hosts
- **Traffic Generation**: Normal traffic via `iperf`, attack traffic via `hping3`
- **Controller Integration**: RYU controller with custom application logic

### Machine Learning Pipeline
- **Dataset**: 27,998 flow records with binary classification
- **Features**: 22 network flow characteristics
- **Preprocessing**: Normalization and feature selection
- **Model Selection**: Random Forest achieved superior performance

### Mitigation Strategies
- **IP Blocking** - Automatic blacklisting of malicious sources
- **Traffic Rerouting** - Redirect suspicious traffic to honeypots
- **Dynamic Rules** - Adaptive OpenFlow rule management
- **Rate Limiting** - Bandwidth throttling for suspicious flows

## 📁 Project Structure

```
DDoS-Detection-using-ML-in-SDN-env/
├── topology.py              # Network topology configuration
├── switchm.py               # Switch management and monitoring
├── mitigation_module.py     # Attack response automation
├── traffic_visualization.py # Real-time traffic analysis
├── rf_model.pkl            # Trained Random Forest model
├── traffic_metrics.pkl     # Traffic analysis metrics
├── PredictFlowStatsfile.csv # Flow statistics dataset
├── active_attacks.csv      # Active attack records
├── attack_history.csv      # Historical attack data
└── mitigation_log.csv      # Mitigation action logs
```

## 🔧 System Requirements

### Core Dependencies
- **Python 3.7+** - Main programming language
- **Mininet** - Network simulation platform
- **RYU Controller** - SDN framework
- **scikit-learn** - Machine learning library
- **pandas, numpy** - Data processing
- **joblib** - Model serialization

### Network Tools
- **iperf** - Network performance testing
- **hping3** - Packet crafting and attack simulation

## 🎯 Key Achievements

- **99.88% Detection Accuracy** - Industry-leading performance
- **Sub-second Response Time** - Real-time threat mitigation
- **Zero Configuration Deployment** - Plug-and-play SDN integration
- **Scalable Architecture** - Supports enterprise network sizes
- **Comprehensive Logging** - Detailed audit trails and analytics

## 🔬 Technical Innovations

- **Flow-based Detection** - No deep packet inspection required
- **Adaptive Thresholds** - Dynamic sensitivity adjustment
- **Multi-model Ensemble** - Combined ML approach for robustness
- **SDN-native Integration** - Native OpenFlow protocol support
- **Automated Response** - Zero-touch attack mitigation

## 🚀 Future Enhancements

- **Deep Learning Integration** - CNN-LSTM for zero-day attack detection
- **Distributed Controllers** - Multi-controller scalability
- **Behavioral Analysis** - User and entity behavior analytics
- **Application-layer Detection** - Layer 7 attack identification
- **Cloud Integration** - Hybrid cloud-deployment capabilities

## 📚 Research Contributions

This project advances the field of SDN security by:
- Demonstrating practical ML-SDN integration
- Achieving real-world performance metrics
- Providing open-source implementation
- Establishing baseline for future research

## 🔍 Validation & Testing

- **Simulated Attacks** - Comprehensive DDoS attack scenarios
- **Performance Benchmarking** - Network throughput analysis
- **False Positive Testing** - Legitimate traffic validation
- **Scalability Testing** - Large network topology simulation

## 🏆 Impact & Applications

- **Enterprise Networks** - Corporate infrastructure protection
- **Data Centers** - Cloud service provider security
- **ISP Networks** - Internet service provider defense
- **IoT Environments** - Smart device network security
- **Academic Research** - Cybersecurity education and research

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Collaboration

I'm interested in exploring collaborations in:
- Cybersecurity research
- Machine learning applications
- SDN development
- Network security innovations

## 📧 Contact

For questions, collaborations, or opportunities:  
📧 [sirisanjana.singareddy@gmail.com](mailto:sirisanjana.singareddy@gmail.com)  
🔗 [GitHub: @siri-sanjana](https://github.com/siri-sanjana)

---

**⭐ Star this repository if you find the research valuable!**