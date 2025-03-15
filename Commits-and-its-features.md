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
