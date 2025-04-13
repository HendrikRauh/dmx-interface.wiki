# Commit overview

## [da5b09f](https://github.com/HendrikRauh/dmx-interface/commit/da5b09ffcbfc330b79a2f36712b25648dae97202)

- Output 1 works only partially
    - Channel shift by 1 (e.g. input: channel 3 = output: channel 2)
    - Channel 2 works sometimes
    - Channel 1 leads to a [strange output on all channels](images/dmx-channels-bug.webm)

- Output 2 works only sometimes
    - Same problems as Output 1
    - Really laggy, DMX-values get not always updated

- Input not implemented/not possible with the current dmx library

## [176a12a](https://github.com/HendrikRauh/dmx-interface/commit/176a12a9b3201f948914ac216e50cb3ff8ad2131)

- Output 1 does not work
- Output 2 works as intended

- Setting `build_flags = -DCORE_DEBUG_LEVEL=0` does not work

- both inputs work partially
    - the interface receives the DMX data but sending the data via ArtNet does not work

## [e39c11c](https://github.com/HendrikRauh/dmx-interface/commit/e39c11c37c026452d634b359b6a952df510d54b5)

> Minimal version, only with the dmx library

- Both outputs work
- Both inputs works
