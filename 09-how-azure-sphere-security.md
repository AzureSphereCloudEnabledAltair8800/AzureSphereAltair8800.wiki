In this unit, you will learn about Azure Sphere security.

Applications on Azure Sphere are secure by default. You must grant capabilities to the application. Granting capabilities is key to Azure Sphere security and is also known as the [principle of least privilege](https://en.wikipedia.org/wiki/Principle_of_least_privilege?azure-portal=true). You should grant only the capabilities that the Azure Sphere application needs to run correctly, and no more.

## Granting access to Mosquitto.org

The Altair emulator will be connecting to test.mosquitto.org. The connection must be declared in the **AllowedConnections** section in the application manifest file.

## Azure IoT Central network endpoints

When connecting to IoT Central you must declare the global device provisioning service endpoint as well as the endpoints for your IoT Central application. Otherwise, The Altair on Azure Sphere application will not be able to connect to IoT Central.

## Network endpoint capabilities

Network endpoints are declared in the application **app_manifest.json** file in the **AllowedConnections** section.

```json
{
    ...
    "AllowedConnections": [
      "test.mosquitto.org",
      "global.azure-devices-provisioning.net",
      "your-iot-central-network-endpoints"
    ],
    ...
}
```

You will learn how to declare IoT Central network endpoints in the following exercise.
