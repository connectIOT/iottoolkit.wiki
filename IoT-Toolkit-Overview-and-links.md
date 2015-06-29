# IoT Toolkit

IoT Toolkit is an open source reference implementation of the Smart Object API as described in Data Models for the Internet of Things

http://iot-datamodels.blogspot.com/

API Summary at:

http://www.slideshare.net/michaeljohnkoster/iottoolkit-wot

It provides a middleware layer for virtualization and integration of data from sensors, actuators, and other IoT devices and data sources. The main focus of IoT Toolkit is that it is model-driven, that is focused on resource modeling using collections semantic hyperlinks. 

![IoT Toolkit Overview](http://vint.sogeti.com/wp-content/uploads/2014/05/3.png)

http://www.slideshare.net/MichaelKoster/iot-toolkit-and-the-smart-object-api-architecture-for-interoperability-35019247

IoT Toolkit implements HTTP/REST, CoAP, and MQTT protocols and acts as a stateful bridge between these different protocols.

http://www.slideshare.net/MichaelKoster/m2m-protocol-interoperability-using-iot-toolkit

http://iot-datamodels.blogspot.com/2013/10/m2m-protocol-interoperability-using.html

IoT Toolkit implements an event model that allows real time event and protocol handling of resource updates and state changes.

http://iot-datamodels.blogspot.com/2013/05/event-models-for-restful-apis.html

The current state of IoT Toolkit is that the SmartObject API is nearly fully implemented. Current focus is on integration of Resource Directories, models, and catalogs.

http://www.slideshare.net/MichaelKoster/iot-toolkit-and-smart-object-api-tutorial-introduction

The roadmap for IoT Toolkit includes integration of application software using Node-RED and web stack IDE features to enable developers to use IoT Toolkit from within composable modular event-driven application software. The SmartObject REST API provides a stateful component that connects seamlessly to the Node-RED event model. Also in the future is a simple GUI builder to create dashboards and onscreen control surfaces for Smart Objects. 

http://www.slideshare.net/MichaelKoster/rest-ap-is-for-iot

http://www.slideshare.net/MichaelKoster/opensourcestackforiot-131017193902phpapp02-35018649