# Welcome to the Universal Spectrum Explorer (USE) wiki!

## API
If you want to add you're own resource for spectral retrieval, it is enough to adhere to this minimal REST interface. 

You can simulate the necessary interface via `curl`
```bash
curl 'https://www.proteomicsdb.org/logic/api/getFragmentationPrediction.xsjs' \
  --data-binary '{"sequence":["AEAEAQAEELSFPR"],"charge":[2],"ce":[30],"mods":[""]}' 
```
## API request
- Please make your endpoint ready to receive Cross-site requests
- Request payload
```json
{
   "sequence":[
      "AEAEAQAEELSFPR"
   ],
   "charge":[
      2
   ],
   "ce":[
      30
   ],
   "mods":[
      ""
   ]
}
```
### Modified peptide example
Modification string representation is defined in [Modification.txt](https://github.com/kusterlab/universal_spectrum_explorer/blob/572cb12942a7ec27d6543c8db4f6c841ff5fca09/support/mods/Modifications.txt). But user can also define new modifications on-the-fly in the UI.
```json
{
   "sequence": [
      "MAEAEAQAEELSFP"
   ],
   "charge": [
      2
   ],
   "ce": [
      30
   ],
   "mods": [
      "Oxidation@M1"
   ]
}
```


### API response
```json

[
   {
      "sequence":"AEAEAQAEELSFPR",
      "precursorCharge":2,
      "collissionEnergy":30,
      "ions":[
         {
            "mz":175.118951167,
            "ion":"y", //optional
            "number":1, //optional
            "charge":1, //optional
            "intensity":0.06837461749793393
         },
         {
            "mz":201.086976467,
            "ion":"b", //optional
            "number":2, //optional
            "charge":1, //optional
            "intensity":0.6250307118447209
         },
         ]
   }
]


```

## Integration into the USE
If an external source adheres to a similar interface as described above, the first test would be replace the URL of Prosit in the [controller.js](https://github.com/kusterlab/universal_spectrum_explorer/blob/572cb12942a7ec27d6543c8db4f6c841ff5fca09/support/js/internal/controllers.js#L403).

If this initial test is successful:
1. Add another button in the [UI](https://github.com/kusterlab/universal_spectrum_explorer/blob/572cb12942a7ec27d6543c8db4f6c841ff5fca09/UniversalSpectrumExplorer.html#L185)
2. Register a callback in the [controller](https://github.com/kusterlab/universal_spectrum_explorer/blob/572cb12942a7ec27d6543c8db4f6c841ff5fca09/support/js/internal/controllers.js#L400-L434)
