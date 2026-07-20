
# Pothole Patrol: Smart Road Maintenance

Final project for the Building AI course

## Summary

Pothole Patrol is an AI-powered system that uses dashcams mounted on municipal vehicles (like garbage trucks or buses) to automatically detect, log, and map road damage in real-time. This helps cities prioritize road repairs efficiently and saves drivers from costly vehicle damage. 

## Background

Potholes are a massive headache for both city infrastructure planners and everyday drivers. 
* They cause billions of dollars in vehicle damage annually.
* Manual inspections by city workers are slow, expensive, and often rely on citizens reporting the potholes.
* Small cracks often turn into large potholes before the city is even aware of them.

My personal motivation for this idea is simply hitting too many potholes on my daily commute! This topic is important because automating road maintenance tracking can save taxpayer money and make roads safer for everyone.

## How is it used?

The solution is used quietly in the background. Cameras are mounted on city vehicles that already drive every street in the city on a regular schedule (like garbage trucks or postal vans). As the vehicle drives, the AI processes the video feed in real-time. 

When a pothole is detected, the system logs the GPS coordinates and severity of the hole, sending it to a centralized map dashboard used by the City Public Works department. Repair crews then use this dashboard to plan their daily routes, tackling the most severe road damage first.

## Data sources and AI methods

The primary data source would be video feeds from dashcams. To train the AI, we would need a large dataset of annotated road images containing various types of road damage (cracks, potholes, fading lines).
* **Data Source Example:** Open-source datasets like the [Global Road Damage Detection Challenge dataset](https://github.com/sekilab/RoadDamageDetector).
* **AI Technique:** We would use Computer Vision, specifically Convolutional Neural Networks (CNNs) for object detection, to identify and draw bounding boxes around potholes in the video frames.

## Challenges

This project does not automatically fix the roads; it only maps them. There are a few limitations and ethical considerations:
* **Privacy:** Dashcams will inevitably record pedestrians, license plates, and private property. The AI must be trained to blur or discard identifying information at the edge (on the device) before sending any data to the city servers.
* **Weather:** Snow, heavy rain, or poor nighttime lighting will severely limit the camera's ability to detect road damage.

## What next?

The project could grow by integrating directly with citizens' smartphones, allowing people to mount their phones on their dashboards to contribute to the pothole map crowdsourcing style. To move forward, I would need assistance from someone skilled in computer vision models (like YOLO) and a front-end developer to build the mapping dashboard.

## Acknowledgments

* Inspiration drawn from various smart city infrastructure initiatives.
* Data source inspiration: RoadDamageDetector by sekilab.
