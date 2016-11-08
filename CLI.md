# Visual Recognition CLI Instructions

# Getting Started

1. Create a Bluemix Account. Sign up in Bluemix, or use an existing account. Watson Beta or Experimental Services are free to use.
2. If it is not already installed on your system, download and install the Cloud-foundry CLI tool.
3. You will need to have the cURL package installed to make HTTP requests from the terminal.
4. If it is not already installed on your system, install Node.js. Installing Node.js will also install the npm command. Make sure to use node version 4.2.1 as specified in package.json or you may run into problems like installation issues.
5. Connect to Bluemix in the command line tool
 
``` sh
  cf api https://api.ng.bluemix.net
  cf login -u <your user ID>
```
# Creating a Visual Recognition Service Instance

1. Create the Visual Recognition service in Bluemix. Note: if you deployed the pre-built application that was used in the other exercise in this lab, a service instance named `visual-recognition-free` will have already been created, and you can skip to the next step.
 
``` sh
  cf create-service watson_vision_combined free visual-recognition-free
```
1. Create a set of service credentials under the id `myKey`
 
``` sh
cf create-service-key visual-recognition-free myKey
```
1. Retrieve your service credentials from Bluemix
 
``` sh
cf service-key visual-recognition-free myKey
```
Keep the API key that is returned handy for the next section.

# Classifying an Image through Command Line

For the following sections, you can refer to cURL commands for the Visual Recognition service here - http://www.ibm.com/watson/developercloud/visual-recognition/api/v3/?curl#

Let's try sending a sample image of a bowl of fruit to the /classify endpoint. You will need to replace the `{api-key}` value with the API key that we returned earlier.

``` sh
curl -X GET "https://gateway-a.watsonplatform.net/visual-recognition/api/v3/classify?api_key={api-key}&url=https://github.com/watson-developer-cloud/doc-tutorial-downloads/raw/master/visual-recognition/fruitbowl.jpg&version=2016-05-19"
```
The response from the service should look something like this:

``` json
{   
    "custom_classes": 0,
    "images": [
        {
            "classifiers": [
                {
                    "classes": [
                        {
                            "class": "fruit",
                            "score": 0.937027,
                            "type_hierarchy": "/foods/fruit"
                        },
                        {
                            "class": "apple",
                            "score": 0.668188
                        },
                        {
                            "class": "banana",
                            "score": 0.549834,
                            "type_hierarchy": "/foods/fruits/banana"
                        },
                        {
                            "class": "food",
                            "score": 0.524979
                        },
                        {
                            "class": "orange",
                            "score": 0.5,
                            "type_hierarchy": "/colors/orange"
                        }
                    ],
                    "classifier_id": "default",
                    "name": "default"
                }
            ],
            "resolved_url": "https://raw.githubusercontent.com/watson-developer-cloud/doc-tutorial-downloads/master/visual-recognition/fruitbowl.jpg",
            "source_url": "https://github.com/watson-developer-cloud/doc-tutorial-downloads/raw/master/visual-recognition/fruitbowl.jpg"
        }
    ],
    "images_processed": 1
}
```
In this response, the identified classes are returned inside the `classes` array, and include the identified class, the `score` or confidence in that class, and the hierarchy of that class, if applicable.


# Train a custom classifier

# Classify an image against the new classifier