Follow this link: <http://openvibe.inria.fr/downloads/> for download.

# Linux Installation

1. Download source code
2. Extract from zip:
* directory you extract to **may not include** spaces or special characters (&,|,(,),etc.)

## Building on Linux

1. Install dependencies:

* run `linux-install_dependencies` script in `/scripts` directory

`$ cd openvibe  `

`openvibe$ cd scripts`

`openvibe/scripts$ ./linux-install_dependencies`

* this will ask you for your password
* after this you should be ready to build!

2. Linux compilation:
* run `linux-build` script in the `/scripts` directory

`scripts$ ./linux-build`

* once the build is complete, all generated files are stored in the `dist/` folder
* build also generates several launch scripts
* to launch an application:

`obenvibe/dist$ openvibe-[application-name].sh`
