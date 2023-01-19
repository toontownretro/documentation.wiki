## History and Motivation
When the original Toontown Online sources leaked (Spotify and Anesidora), we sought out to get the sources building and running as they were intended, using the original build scripts within the sources, and within a development environment that was as close to the VR Studio as possible.

Additionally, we saw the benefits of adopting the development environment and philosophy of the VR Studio.  From prior experience working on Panda3D projects, extending the engine with new C++ libraries was often a hassle, requiring custom code for building, generating Python interfaces, and installing the library.  This is because main Panda3D now uses a self-contained and monolithic build system.  Game projects and extension libraries are completely isolated from the engine and its build system.  However, it is convenient to have them be built and installed using the same rules and within the same environment as the rest of the engine.

The VR Studio did not have this issue, because they utilized the ppremake build system, which was designed to support such a philosophy.  In ppremake, components of the engine are modular packages within the build system, using a shared set of rules and configuration options to build and install them.  Game-specific projects are simply additional packages within the build system.

Furthermore, ppremake was utilized by the VR Studio for their asset pipelines.  It was capable of generating a Makefile pipeline to export, compile, and install all of the game assets from source.  This made it convenient to manage the asset pipeline of a large game with potentially thousands of assets, and is another feature missing from main Panda3D.

From this, we decided to restore the ppremake build system and recreate the development environment used by the VR Studio, not only so we could get the leaked Toontown Online sources building and running, but to also provide a solid foundation for working on new game projects.

## What is the Player?

The Player is our custom version of the Panda3D engine and our recreation of the VR Studio development environment, that solves the goals described above.  It is a hierarchy of repositories, or trees, that make up the development environment, game engine, and game projects.

In main Panda3D, all of the engine-level trees (such as dtool, panda, etc) are contained within one monolithic repository.  We decided to split out the trees into separate repositories to match the VR Studio philosophy.

Furthermore, it utilizes the original ppremake build system, which has been completely restored and updated to build modern Panda3D on modern platforms.  It is used to build code _and_ assets for game projects.

Aside from that, the engine itself is being actively maintained and contains several differences between main Panda3D.  To name a few, the animation system has been completely rewritten to be more flexible and performant.  All rendering is completely shader-driven, and we've implemented an extendable shader generator system with support for precompiled shader variations.  We've also made numerous optimizations to the code to improve performance, and improved multithreading support.  Various additional features have been added in support of the Team Fortress 2 remake in the Player.
