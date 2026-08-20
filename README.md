**Wildlife Animal Detection (Edge AI on ESP32)**
A lightweight TinyML computer vision pipeline deployed on a resource-constrained ESP32 microcontroller for real-time edge animal detection and classification across 6 wildlife classes. The system leverages an INT8-quantized FOMO (Faster Objects, More Objects) architecture to enable real-time on-device inference without reliance on cloud processing. 
**Key Features & Highlights**
Edge AI & Quantization: Deployed an INT8-quantized FOMO object detection model specifically designed for low-power microcontroller environments.  
Resource Optimization: Achieved a fast 671 ms on-device inference latency while operating within extreme memory constraints—consuming only 138 KB RAM and 81 KB Flash storage.  
Multi-Class Wildlife Classification: Trained to accurately identify and classify 6 distinct animal classes directly from image streams. 
End-to-End TinyML Pipeline: Managed the complete workflow from raw dataset curation and labeling to quantization, C++/Arduino firmware integration, and hardware validation.  
**Tech Stack & Embedded Tools:**
Algorithms & Frameworks: FOMO (Edge AI / TinyML), INT8 Quantization  
Target Hardware: ESP32 Microcontroller (ESP32-CAM / OV2640 module) 
Development & Deployment: C++, Arduino IDE / ESP-IDF, Edge Impulse  
