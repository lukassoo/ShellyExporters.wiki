## Setup

Before running a docker run command make sure you know what you want

### Memory

Exporters usually start with a low memory consumption around 20-30 MiB, however they grow with time.  
If you want to limit container resources then currently the recommended minimum amount of memory for each exporter is **200 MiB**.  

Going lower makes it more likely to run out of memory and crash the exporter.

### Directory

Make sure you have the target directory created.  
Each exporter has its own directory and config file in the example docker run command.

For example:  
docker run --name ShellyPlugExporter -d -p 9918:9918 -v **/etc/shellyPlugExporter**:/Config lukassoo/shelly-plug-exporter

Requires the directory "**/etc/shellyPlugExporter**" to exist.  
You can change the directory to your liking, only the ":/Config" part has to stay - this where the exporter is looking inside the container.

### Port

Make sure the port for a given exporter is available.  
The run command includes a part with "-p" in it like this:  

    -p 9918:9918"  

This uses the host port 9918 and forwards it to 9918 inside the container where the exporter listens for requests.
 
You can always change the host/first part and use a different port if you are using is for something else or you plan on using multiple instances of a given exporter.  
You can also change the listen port the exporter will listen on inside the container in the [[Config|Config]].  
(Don't forget to change the second part or use an appropriate network in docker)

### Architecture

Make sure you choose the right architecture depending on where the exporter will run.

There are 3 main architectures that are commonly used:
- x86 64 bit - A regular desktop or server machine with a Intel / AMD processor
- ARMv8 (64 bit) - Newer Raspberry Pi (3 series or newer) or comparable SBCs (Single Board Computer) with ARM based processors
- ARMv7 (32 bit) - Older Raspberries or other SBCs with older 32 bit ARM processors 

Note:  
There is also the possibility of running a 32 bit operating system on a 64 bit ARM processor.  
Regular desktop/server systems are mostly all 64 bit but Raspberries can still be used with 32 bit versions quite commonly.

If you have a 64 bit processor and system -> Go for a ARMv8 64 bit  
If you have a 32 bit processor -> Go for ARMv7 32 bit 

### Non-Linux platforms

The default paths assume a Linux file system.  
If you want to run this on Windows or anywhere else you will have to change the paths to be platform appropriate.  
Exporters are .NET applications so anywhere the .NET Runtime can run they should be able to run on it.