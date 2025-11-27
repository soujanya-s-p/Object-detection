# Real-Time Object Detection on Raspberry Pi

**Timeline:** May 2023 – June 2023  
**Team:** Solo  
**Objective:**  
Implement live object detection on Raspberry Pi using Edge AI and OpenCV for surveillance and automation use-cases.

## Tools & Technology
- Raspberry Pi 3B
- Pi Camera Module (5MP wide-angle)
- Python, OpenCV
- Edge Impulse for model training
- WS2812B RGB LED strip (for output indication)
- HX711 Load Cell (optional integration for weight measurement)

## Key Features Implemented
- Object detection with bounding boxes and labels
- Live video processing on low-power hardware
- Partial integration of Edge Impulse-trained model
- RGB LED feedback based on detection (optional)

## Work Flow
1. Data acquisition and labeling with Edge Impulse
2. Transfer learning model training on cloud / Edge Impulse
3. Model deployment to Raspberry Pi
4. Real-time classification of objects from camera feed

## Output / Media
- Video: `object_detection_demo.mp4`
- Photos: `RPi_setup.jpg`
- PDF report: `Object_Detection_Report.pdf`

## Challenges Solved
- Optimized frame rate for real-time detection
- Integrated camera module with Raspberry Pi software stack
- Adapted Edge Impulse model for low-resource device

## Future Work
- Expand dataset for more object categories
- Integrate weight sensing for retail or automation applications
- Improve detection accuracy with additional preprocessing

## Skills Highlighted
- Edge AI deployment
- Computer vision on embedded systems
- Python and OpenCV
- Hardware-software integration
