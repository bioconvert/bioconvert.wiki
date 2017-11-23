Just type:

    module load bioconvert

For information, for version 0.0.7, the module looks like:


    #%Module1.0
    proc ModulesHelp { } {
    "puts stderr "Type bioconvert --help for details"
    }
    module-whatis "blabla"
    module load singularity/2.4
    set-alias bioconvert "singularity run PATH2IMAGE/bioconvert_0_0_7.simg"
