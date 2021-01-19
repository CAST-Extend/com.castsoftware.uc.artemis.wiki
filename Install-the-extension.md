# Artemis : Automatic Framework Detector
## Download the extension
Download the extension either from this repository or CAST Extend.  
The extension comes as a Nupkg. Once extracted ( you need to extract it as an archive ), you should find the ArtemisInstaller.exe . 
You can launch the executable. The installer will guide you through the different steps, and install the Artemis workspace.
 
## Install the Neo4j extension
Take the .jar package named 'artemis.jar' in the extracted archive. Drag & drop this file in the Neo4j plugin folder ( By default this folder is located in %CAST IMAGING INSTALLATION FOLDER%\neo4j\plugins )

After this operation, you'll have to restart your Neo4J instance. The service to restart is labeled "CAST Imaging System - Neo4j Graph Database"

💡 If you try to replace an existing plugin file, you'll have to stop the instance first.

:warning: Don't forget to allow this extension in your Neo4j configuration file. For more information, please refer to the official documentation

## Reach the Neo4J Browser
Once the extension is installed, the first step will be configure the extension.  
Open your navigator and type the URL of your Neo4j Server ( for a local installation, the server should be under localhost:7474 ). A Neo4j web browser console should now be displayed asking you to log into the system. Log into it.  

:warning: If the 'log tile' is not showing up, type `:server connect` to open it. 

Please refer to your CAST Imaging administrator for more information on this login step and the required credentials.

## Set the workspace

⚠️ You'll need to repeat this step when you update the extension

Change the path of the Artemis workspace. The workspace corresponds to the folder where you installed Artemis.
By default, if this parameter wasn't changed during the installation this folder is located under your %PROGRAM FILES%\ArtemisWorkspace folder.

Replace the path parameter by the path of this folder.
```python
    CALL artemis.set.workspace(String path)
```

Example:
```python
    CALL artemis.set.workspace("c:/user/John/ArtemisWorkspace/")
```

:warning: _Make sure to replace all the "\\" by "/" in the path.

If some files are missing in the workspace, you'll see the message associated to it. 

## Import the list of known frameworks 


***
### ⚠️ If the Demeter Extension is not installed, follow this instructions. 
#### You can skip it if the Demeter jar is present in the plugin folder of Neo4J

Take the .jar package named 'friendly-neo4j-exporter-1.3-ALPHA.jar' in the extracted archive. Drag & drop this file in the Neo4j plugin folder ( By default this folder is located in %CAST IMAGING INSTALLATION FOLDER%\neo4j\plugins )

After this operation, you'll have to restart your Neo4J instance. The service to restart is labeled "CAST Imaging System - Neo4j Graph Database"

💡 If you try to replace an existing plugin file, you'll have to stop the instance first.

:warning: Don't forget to allow this extension in your Neo4j configuration file. For more information, please refer to the official documentation

***


If you working in offline mode and your configuration isn't enriched yet, you can load a pre-populated list of known-frameworks to start the detection. To do so, execute the following command : 

```python
    CALL fexporter.load(String pathToArtemisFrameworksZip)
```

Example : 
```python
    CALL fexporter.load("c:/user/John/ArtemisWorkspace/ArtemisFrameworks.zip")
```



***
