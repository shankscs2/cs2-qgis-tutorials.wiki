>[!IMPORTANT]
> Exporting to RAW is no longer required, however I am choosing to leave this here as an example of how to set up a Python script in QGIS. See [Converting to PNG](https://github.com/shankscs2/cs2-qgis-tutorials/wiki/From-zero-to-heightmap:-A-full-tutorial#converting-to-png) for natively supported QGIS export.


# Script

```python
import subprocess

TEMP_CMD = "gdal_translate -ot UInt16 -of ENVI -scale [min_height] [max_height] 0 65535 -outsize 4096 4096 [source_file] [destination_file].raw"

def export(cmd):
    subprocess.run([x for x in cmd.split(" ") if x != ""])

def main(cmd):
    export(cmd)

main(TEMP_CMD)
```


# Placeholder explanations
- `[min_height]` should be replaced with the lowest elevation in your DEM, minus 100-200m to provide space for tunnels
- `[max_height]` should be `[min_height]` + 4096
- `[source_file]` should be replaced with the file path of the DEM you want to convert
- `[destination_file]` should be replaced with where you want to save the file

>[!IMPORTANT]
> The `subprocess` command is splitting the commands on spaces, so avoid space in the file paths that this command is running on. If you have space in your file path, it will not work.

# Partial script generation
You can generate the majority of `TEMP_CMD` by adding the `-scale` and `-outsize` parameters as Additional command-line options from the Translate (Convert Format) dialog:
- Select `Raster -> Conversion -> Translate (Convert Format)`
- Add the parameters to the Additional command-line parameters field
- Set Output data type to `UInt16`
- Click the three dots next to the Converted field to choose a place to save the output to disk (choose `.png`)
- Copy the resulting `gdal_translate` command from the GDAL/OGR console call text box
- Change the `-of` parameter to `ENVI` and and the extension on the output to `.raw`

# How to run
- Click the Python logo at the top of the Processing Toolbox (right hand side)
- Create New Script
- Paste in and change the placeholder parameters
- Click run