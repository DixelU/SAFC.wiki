CLI mode is enabled when SAFC is started with any nonzero number of arguments. 
No GUI will be created for SAFC in this mode, the merge will be started immediately once the config will be parsed correctly.
The info which was visible before only in GUI (Tracks number progression) - will be visible in console log.

- ### First Argument (optional)
  - Path to the merge config of the following structure. 

    ```js
    {
        "global_ppq_override": 3860,                      // optional; signed long long int;
        "global_tempo_override": 485,                     // optional; double;
        "global_offset_override": 4558,                   // optional; signed long long int;
        "save_to": "C:\\MIDIs\\merge.mid",                // optional; string (utf8)
        "files":
        [
            {
                "filename": "D:\\Download\\Downloads\\Paprika's Aua Ah Community Merge (FULL).mid",
                "ppq_override": 960,                      // optional; unisnged short;
                "tempo_override": 3.94899,                // optional; double;
                "offset": 0,                              // optional; signed long long int;
                "selection_start": 50,                    // optional; signed long long int;
                "selection_length": 50,                   // optional; signed long long int;
                "ignore_notes": false,                    // optional; bool;
                "ignore_pitches": false,                  // optional; bool;
                "ignore_tempos": false,                   // optional; bool;
                "ignore_other": false,                    // optional; bool;
                "piano_only": true,                       // optional; bool;
                "remove_remnants": true,                  // optional; bool;
                "remove_empty_tracks": true,              // optional; bool;
                "channel_split": false,                   // optional; bool;
                "ignore_meta_rsb": false,                 // optional; bool;
                "rsb_compression": false,                 // optional; bool;
                "inplace_mergable": false,                // optional; bool;
                "allow_sysex": false                      // optional; bool;
                "enable_zero_velocity": false,            // optional; bool;
                "apply_offset_after": false               // optional; bool;
            }
        ]
    }
    ```