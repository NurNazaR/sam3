Load factor (in percentage) estimation using ordinary camera
* Usually cargo is transported in rectangular containers by a ship, airplane, truck
* Ordinary camera is placed at the door (front wall)
* Deployment of the lightweight model in edge device (NPU or alternative)
* Yolo 26 nano model will be trained to estimate fill ratio
* Difficult to collect labelled dataset
    simulating/rendering the container and cargo (boxes)
    variation in depth/height/width of the container, number, location and size of the boxes
    autolabeling using SAM2 (SAM3 currently) will be used for 

* We need to investigate what inputs (x) are needed for yolo26n training to get y (fill ratio)
* getting ready dataset of (x, y) pairs is difficult; so we want to use SAM3 as auto labelling tool that will provide yolo26n ready dataset; 
* getting 3d precise reconsctruction of the 2d image with container and items in there and calculating the volume of the overall items might be tricky


