![Architecture Diagram](https://github.com/amogh-kalalbandi/gadget-spec-bot/blob/main/architecture/Gadget-rag-architecture.jpg)


The Architecture of the project is a bit different compared to what was taught to us in the course. The Flask server is added to overcome a last minute error which was blocking the entire application. The model encoder i.e. Sentence transformer started giving import issue. Due to this issue, the encoder was deployed as a flask server which returns the vector which can be then used for Augmented generation.