Welcome to the DevEnvLauncherForMRemoteNG wiki!


This is meant as a simpe utility to launch multiple external apps from mRemoteNG. Create a "connection" using an External Tool and pass the configuration name to launch all applications deffined in the json configuration file (if no file is present a sample configuration will be created on first launch).


## sample External Tool configuration
![Sample External Tool screenshot](https://github.com/2sysel2/DevEnvLauncherForMRemoteNG/blob/master/sampleMRemoteConfig/sample_external_tool.png)
## sample connection
![Sample Connection Screenshot](https://github.com/2sysel2/DevEnvLauncherForMRemoteNG/blob/master/sampleMRemoteConfig/sample_connection.png)

## JSON Configuration Sample
`[
  {
    "Name": "sampleConfig1",
    "Configurations": [
      {
        "Path": "C:\\path\\to\\executable1",
        "Arguments": "params"
      },
      {
        "Path": "C:\\path\\to\\executable2",
        "Arguments": "params"
      }
    ]
  },
  {
    "Name": "sampleConfig2",
    "Configurations": [
      {
        "Path": "C:\\path\\to\\executable3",
        "Arguments": "params"
      },
      {
        "Path": "C:\\path\\to\\executable4",
        "Arguments": "params"
      }
    ]
  }
]`