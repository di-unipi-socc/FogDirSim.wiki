The application lifecycle is described by 5 states:
![Lifecycle automa](https://github.com/alessandro308/FogDirSimulator/blob/master/docs/img/automa.png?raw=true)

# The application package journey, from your computer to the simulator database
The application file during the _start state_ is on your computer. It is a `.tar.gz` file, compiled with IOx that includes a `yaml` description of your application. The simulator uses that description to know the application's name and the estimated resources usage.

Then, you can upload the application on the simulator (equally on FogDirector). To do this you can use `POST /api/v1/appmgr/localapps/upload` specifying the `x-token-id` (we assume from now that every future calls have that parameter) and `publish-on-upload` (optional) parameters.
The simulator receives the application and saves it. A new application id is returned and a document in the _applications_ collection is created.

In order to install it on a device (assumed already inserted), a _myapp_ have to be created. A _myapp_ is a deployment and can be created using the function `POST /api/v1/appmgr/myapps` and as payload the application description: `{"name":appname,"sourceAppName":"c36d727c-e9c5-46ed-bc7ecbdd5cf49786:1.0","version":"1.0","appSourceType":"LOCAL_APPSTORE"}`. Even in that case, an identifier is returned.
In the simulator, the _myapp_ is saved as a document in the _myapps_ collection.

# Database structure
### _application_ collection
```json
{
    creationDate: unixtime,
    lastupdateTime: unixtime,
    descriptorSchemaVersion: "2.0",
    info: {
        name: "NettestApp2"
        description: "to address different ports used by different apps "
        version: "1"
        author-link: "http://www.cisco.com"
        author-name: "Cisco Systems"
    },
    app: {
        type: "lxc", 
        kernel-version: "3.8",
        cpuarch: "x86_64",
        resources:{
            profile: "c1.small"
            network: {
                interface-name: "eth0",
                ports:{
                    tcp: [9000]
                    udp: [12000]
                }     
        }  
    },
    signed: false,
    appid: 123456,
    version: "1",
    name: "NettestApp2",
    description:  "to address different ports used by different apps",
    apptype: "lxc",
    published: false,
    resources: {
        profile: "c1.small",
        network:{
            interface-name: "eth0",
            ports:{
                tcp: [9000]
                udp: [12000]
            }     
        }
    },
    cpuUsage: 0,
    memoryUsage: 0
}
```