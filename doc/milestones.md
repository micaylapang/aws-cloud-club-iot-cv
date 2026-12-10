## Minimum Viable Product (MVP): AI-Powered Waste Classification System

Our MVP will be a laptop-based image recognition application that demonstrates the core functionality of our proposed smart recycling sorter without requiring physical sorting hardware.

Users can capture an image of a waste item using a laptop webcam or upload an existing image. A computer vision model (YOLOv8 or MobileNet) will identify the item's category and predict its appropriate disposal method: recycling, landfill, or special handling. The system will display the classification result, model confidence score, and a brief explanation of the recommended disposal method. Users can also manually correct incorrect predictions, providing feedback for future model improvements.

The application will integrate with AWS cloud services. Amazon S3 will store submitted images, AWS Lambda will process classification events, and Amazon DynamoDB will maintain structured classification records and user feedback. A dashboard will visualize waste classification statistics, identify common contamination sources, and track classification accuracy.

**Core MVP Features:**
1. Webcam-based image capture and image upload.
2. AI-powered recognition of 6–8 predefined waste categories.
3. Automated disposal recommendations (recycling, landfill, or special handling).
4. Confidence scoring and low-confidence prediction handling.
5. Manual classification correction and user feedback.
6. AWS-based image storage and classification data management.
7. Analytics dashboard for waste classification and contamination trends.

This MVP will validate the feasibility of AI-powered waste classification and AWS-based data management. Future iterations can extend the system into a physical smart bin with load cells, IR sensors, an automated diverter mechanism, and AWS IoT Greengrass for edge deployment and remote model updates.
