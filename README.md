# HT-MEK v3.4 + Camera Porting Bundle

This folder contains the notebooks and local assets needed to conduct HT-MEK experiments.

## Included

- `HTMEK_Patterning.ipynb`
- `HTMEK_Camera.ipynb`
- `UI_images/`
  - original valve/base PDFs
  - generated base images
  - generated overlay PNGs used by the chip UI
- `recordings/`
  - saved valve recording markdown files
- `requirements.txt`

## Python Packages

Install the packages listed in `requirements.txt` on the target computer.

## Hardware/Software Assumptions

The camera notebook expects:

- digiCamControl installed on Windows, usually at `C:\Program Files (x86)\digiCamControl`
- `CameraControlRemoteCmd.exe` available through digiCamControl
- the Modbus valve controller reachable at the IP address configured in the notebook
- the same valve wiring/map as the current HT-MEK setup

## Notes

Keep the notebooks in this folder beside `UI_images/`. The UI code uses relative paths like `UI_images/generated/...`, so moving the notebooks without the image folder will break the visual chip UI.
