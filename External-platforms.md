VIP executions take files as inputs and outputs, and VIP downloads and uploads from/to different data storage.
The default storage used in VIP is a distributed one accessible from the VIP portal through the "File Transfer" tool.
This is transparent for the user, and this corresponds to this simple data flow :
1. user uploads input data on VIP's distributed storage
1. user executes an application that uses these inputs to produce outputs on VIP's distributed storage
1. user downloads the results from VIP's distributed storage

However, in the cases where the inputs is already present in an external storage platform, it is more efficient to skip the first step and to make the execution use directly the data from the external storage.
In a similar manner, the last step is also skipped by uploading the results directly on the external platform.

Currently, 2 external platforms are supported on VIP: **Girder** and **Shanoir**.
Though not exactly an external platform, it is also possible to use some basic file management protocol to manage data directly from/to a local storage directly accessible from the execution platform.

# Girder

### VIP Configuration

To use an existing girder platform as an external platform, a VIP admin must declare it in VIP (in database). This requires:
- a unique prefix (like `awesommeGirder`)
- the girder platform URL

Note that a VIP plugin for Girder exists. In this case, the Girder platform must also be declared in the VIP CORS configuration.

### User configuration

An user willing to use a girder platform configured in VIP must provide a Girder API key to VIP.
The key must be created in its Girder account page, and provided to VIP through a REST API.

If the VIP plugin exists in Girder, the plugin can do it automatically in a specific VIP tab in the Girder account page.

### Usage

If well configured, an user can use girder file as inputs and girder folders as inputs through the VIP REST API using this format:

```
"fileInput" : "awesommeGirder:xxxxxxxxx"
```

where `xxxxxxxx` is the girder id (sha1) of the desired file or folder.

# Shanoir



# File transfers