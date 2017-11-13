# Supported models

| Models        | Supported     | Mode    | Samsung o.s. |
| :-----------: |:-------------:| :------:|:------------:|
| Series C      | Yes           | Legacy  |              |
| Series D      | Yes           | Legacy  |              |
| Series F      | Yes           | Legacy  |              |
| Series H      | `No`          | Pin     |              |
| Series J      | `No`          | Pin     | Tizen        |
| Series K      | Yes           | Socket  | Tizen        |

Tizen support started in ~2015, of which the pin/encryption came later
## Modes

### Legacy
`--method legacy` For legacy mode to work you don't need websockets. This will work out of the box with a normal ip address as instructed in the readme.

### Socket
`--method socket` Socket support works on semi new models.

### Pin
Pin mode request a pin code on your t.v. model before it will start to work. This is not yet supported! This also uses an encrypted which is not yet open-source.
