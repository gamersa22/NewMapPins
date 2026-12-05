# WIP - refactoring for MapPins

- [x] filter names
- [x] filter tooltips
- [x] pin tooltips
- [x] correct draw level (partially, see #draw_level)
- [x] correct size (partially)
- [x] add scale
- [x] try to build a pool and reuse controls, ~~otherwise sync checkboxes on different panels~~
- [x] remember previousOffsetX (can't fully test)
- [x] listen for filter rebuilt and reacnhor my custom filter
- [x] atlases
- [x] tooltip bug - hide when quickly mouse over something else
- [x] localization
    - [ ] have to recheck, some translations are missing or in incorrect lang (ZH : Running)
- [ ] console support
- [ ] rework of data format
- [ ] performance test points
- [ ] async support
- [ ] tooltip strings move out?
- [ ] compass support
- [ ] make pool actually work (acquire and free checkboxes)

- [ ] is it OK to hide filter checkbox based on nil return from getPins?
- [ ] rethink checkbox reanchoring (reuse default function?)
