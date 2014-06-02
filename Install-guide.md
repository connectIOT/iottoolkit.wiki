**IoT Toolkit install guide (Linux)**

Until setuptools are integrated into IoT Toolkit, it needs to be manually installed with dependencies. This is a quick reference guide for installing IoT TOolkit on a Linux platform.

**Prerequisites:**

Python 2.7 or later with isodate library

Update Python to the latest version 

Install Python setuptools:
+ EasyInstall
+ pip

**rdflib installation:**

pip install rdflib 
should install isodate and other dependencies

**rdflin plugins needed - can be installed from their github repositories:**

+ rdf-json plugin
sudo pip install git+git://github.com/RDFLib/rdflib-rdfjson

+ json-ld plugin
pip install git+git://github.com/RDFLib/rdflib-jsonld

**Install IoT Toolkit:**

Copy IoT Toolkit directory with core, examples, and modules subdirectories to your local directory of choice and set your pythonpath to include this directory. 

The example demo script should start up an instance of IoT Toolkit and connect to the smartobjectservice.com MQTT broker.