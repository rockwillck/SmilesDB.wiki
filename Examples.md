# WolframLanguage (Mathematica)
This is a [community post](https://community.wolfram.com/groups/-/m/t/3327619) that we wrote about using SmilesDB in WolframLanguage.

```mathematica
getRandom[n_Integer]:=Molecule/@ImportString[URLRead["https://smilesdb.org/api/smiles/random/"<>ToString[n],"Body"],"JSON"] 
```
```mathematica
getShortest[n_Integer]:=Molecule/@ImportString[URLRead["https://smilesdb.org/api/smiles/short/"<>ToString[n],"Body"],"JSON"] 
```
```mathematica
getLongest[n_Integer]:=Molecule/@ImportString[URLRead["https://smilesdb.org/api/smiles/long/"<>ToString[n],"Body"],"JSON"] 
```

# JavaScript
The Explore page calls the API. You can see its code on [Github](https://github.com/rockwillck/SmilesDB/blob/main/static/explore.js).
```javascript
fetch("/api/full").then(
    x => x.text()
).then(
    x => {
        mols = JSON.parse(x)
        console.log([...mols])
    }
)
```