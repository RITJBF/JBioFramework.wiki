This is the Roadmap page where our plans for future development will be listed.

### Stage 1
- [x] Hydrogen Release

### Stage 2
- [x] Helium Release
    - [x] 1D Electrophoresis Simulation
    - [x] Marvin Sketch Integration
    - [ ] ~~Fix Ion Exchange Chromatography simulation~~

### Stage 3
- [ ] Lithium Release
    - [ ] Separate program into individual simulations that can be run separately that share a common protein java library
        - [ ] Take out commonly used functions and classes and create a java library containing these functions and classes.  Make a separate branch for this library.
        - [ ] Update Ion Exchange Chromatography
            - [ ] Fix Ion Exchange Chromatography simulation
            - [ ] Create a separate branch and configure to use the protein library. 
            - [ ] Add Marvin Sketch tab.
            - [ ] Create build system and configure Travis-CI to automatically build the program and upload if the commit is tagged for release
        - [ ] Update 1-Dimensional Electrophoresis
            - [ ] Create a separate branch and configure to use the protein library. 
            - [ ] Add Marvin Sketch tab.
            - [ ] Create build system and configure Travis-CI to automatically build the program and upload if the commit is tagged for release
        - [ ] Update 2-Dimensional Electrophoresis
            - [ ] Create a separate branch and configure to use the protein library. 
            - [ ] Add Marvin Sketch tab.
            - [ ] Create build system and configure Travis-CI to automatically build the program and upload if the commit is tagged for release
        - [ ] Update Tandem Mass Spectrometer
            - [ ] Create a separate branch and configure to use the protein library.
            - [ ] Add Marvin Sketch tab.
            - [ ] Create build system and configure Travis-CI to automatically build the program and upload if the commit is tagged for release

### Stage 4
- [ ] Beryllium Release
    - [ ] Added High-Performance Liquid Chromatography (HPLC) simulation
    - [ ] Update to current version of Marvin Sketch

## Future Plans 