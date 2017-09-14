# Getting started

This tutorial shows you how to use VIPER for some example .bam files and variant calls.

## Starting VIPER

### Step 1: Check requirements

To run VIPER and IGV, a Java version of at least 1.8 is required. You can check your Java version by running `java -version` in a console. You also need a modern web browser for a proper functioning VIPER web interface. 
If you are running Linux, it is recommended to install `Xvfb` to run IGV in a headless environment:

`sudo apt-get install xvfb`

### Step 2: Download VIPER and example data

Go to [VIPER GitHub releases](https://github.com/MarWoes/viper/releases) and download the latest `.zip` file. This file contains the VIPER and IGV jar files as well as some configuration files. Then download the [example .bam files and variant calls](https://uni-muenster.sciebo.de/index.php/s/Qf6xIn2WDOyHhFN).

Extract both archives into a single folder (this eases configuration later on). Your folder should now contain the following files and directories:
* bam/
  * SIM1.bam
  * SIM1.bam.bai
  * SIM2.bam
  * SIM2.bam.bai
* config.json
* example-variant-calls.csv
* igv.jar
* igv.properties
* VIPER.jar

### Step 3: Configuration
VIPER may be configured using the `config.json` file. A detailed overview over possible parameters can be found in the repositories [README](https://github.com/MarWoes/viper/blob/master/README.md). For the example data it is sufficient to specify only the required parameters:

```json
{
  "analysisFile": "example-variant-calls.csv",
  "workDir": "workdir",
  "bamDir": "bam",
  "fastaRef": "hg19"
}
```
The `workDir` parameter defines the directory VIPER uses to store the decision making progress and temporary visualization data, so make sure to not delete this directory.

### Step 4: Starting and accessing VIPER

To start VIPER, execute 

`java -jar VIPER.jar`

If there is no `Xvfb` installaltion, this will open an IGV window to visualize variants. This window must not be closed as VIPER is using it for visualization purposes. Once IGV and VIPER have sucessfully started, you can open the web interface by accessing [http://localhost:8090](http://localhost:8090).