# OrbitalX
A spacecraft orbital analysis and simulation technology demonstrator written in C++ with the bgfx graphics abstraction layer.

![Orbits](images/geo.gif)

Pictured: ISS (International Space Station), CSS (Chinese Space Station aka Tiangong), Imaginary satelite.

![Follow View of the SpaceX Dragon](images/orbit.gif)

Image of the orbits of the ISS and CSS (Tiangong) taken from geostationary orbit.

![Top Down View from the North Pole of an Equitorial Satelite Manuvering](images/maneuver.gif)

Top down view from the North Pole of an equitorial satelite maneuvering.

![Actual representation of what Africa would look like from a 400km orbit if taken with a 5mm lens](images/fisheye.png)
Distortion effect observed from a simulated 5mm lens mounted on a Full-Frame Sony Camera flying above Africa. [That's not a bug btw, thats actually how it looks](https://science.nasa.gov/earth/earth-observatory/fisheye-over-sinai-147993/)

## Features
- Line of sight satelite passover prediction
- Satelite position prediction
- Manuver nodes on simulated satelites
- SGP4 Propagator for loading Satelite TLE(s)
    - (using libsgp4)
- Custom BGFX Rendering Backend compatible with Vulkan and Metal (macOS)
    - Featuring multiple views from polar, geostationary, and low earth orbits.
    - Follow mode that moves the camera to track a satelite
    - Reverse depth buffer to render far away objects (the moon)
- Keplerian based position prediction for non SGP4 entities*
    - RK4 Integrator
    - J2 Pertubation
    - U.S. Standard Atmosphere, 1976 data for very crude orbital decay prediction
- Cross platform support for Linux (appimage) and MacOS (.app)

## Download
Go to the release tab and grab a build.

> [!NOTE]
> Please note that only x86 Linux machines and ARM-based macOS devices are supported. There is no support for Intel x86 MacBooks or Linux on ARM.

> [!WARNING]
> I don't have this executible signed by a trusted authority on macOS for obvious reasons. You will get a message saying Apple can't verify if the project is not malware. Please click the question mark icon to the top right and follow the instructions. It will lead you to a page where you can then click "launch anyways".

![Macos Warning Screen](images/macos.png)


## Building from scratch
Clone this project, recursively:

```sh
git clone git@github.com:InSynchronous/OrbitalX.git --recurse-submodules
```

> [!WARNING]
> If you use a questionable antivirus, it will trigger wrongly about "OrbitalX/submodules/bx/tools/bin/darwin/bin2c", claiming it's `behavioral_detection_30_execution_and_evasion`
> This is completely harmless and isn't even used by the OrbitalX project at all. Check online if you want. **BX is a very popular library, literally used in Minecraft Bedrock Edition itself.**

Build bgfx on linux:
```sh
cd submodules/bgfx
make linux-gcc-release64
```

Build bgfx on MacOS:
```sh
cd submodules/bgfx
make osx-arm64-release
```

This will take an insane amount of time. Be aware.

Ensure `GLFW` is installed.

Linux:
```sh
./build-linux.sh
```

MacOS:
```sh
./build-osx.sh
```

You should now have an executable in build:
```sh
./build/OrbitalX
```

### .app file
See `MACOS.md`.

## Copyright
This project is distrobuted under the MIT licence. See `LICENCE`.
Exceptions to this licencing include the following:

```sh
$ tree assets
assets
├── images
│   ├── earth.jpg  # Image Credit: NASA
│   └── moon.jpg   # Image Credit: NASA
├── models
│   └── Dragon.obj # Model Credit: House-From-Scratch (CGTrader)
```

Thanks to whoever runs this page for the royalty free SpaceX Dragon model. Love from the USA :D.
[House-From-Scratch](https://www.cgtrader.com/designers/house-from-scratch)

## AI usage
The vast majority of the code in this project was written by hand by myself without the use of AI coding harnesses. I did in fact use opencode roughly twice to deal with build system errors and submodules. Unless otherwise stated, most code is written by me, and in cases where code was taken from sources such as Wikipedia, I made sure to note it down in the comments.
