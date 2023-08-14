# Oops, All Arrows Mod API
Looking for content? [Go Here](https://github.com/CoolModder/Towerfall-Redemption/wiki/Oops,-All-Arrows-Mod)
***
## Accessing API
In your FortRise Module, add this to the bottom to reference the API:
```       
[ModImportName("com.fortrise.OopsArrowsMod")] 
public static class OopsArrowsModImports
{
    // Fields are imported
    public static Action<MatchVariants, Variant> AutoLinkArrowStartVariants; 
    public static Action<ArrowTypes, string, string, string> AddCustomArrow; 
    public static Action<ArrowTypes, string, string, string, string> AddCustomArrowSpawn;  
    public static Action<Pickups, string> AddCustomPickup; 
    public static Action<Pickups, string, string> AddCustomPickupSpawn;
}
```
Then add this in Load():
```
public override void Load()
{
    typeof(OopsArrowsModImports).ModInterop();
}
```  
## Using API
### AutoLinkArrowStartVariants
Usage:
```
OopsArrowsModImports.AutoLinkArrowStartVariants(MatchVariants variants, Variant VariantToBeLinked);
```
Description:
Links all start with arrow type(s) variants to the provided VariantToBeLinked.

### AddCustomArrow
Usage:
```
OopsArrowsModImports.AddCustomArrow(ArrowTypes Arrow, string StartVariant, string ExcludeVariant, string TowerTheme)
```
Description:
Adds the arrow type Arrow to the custom arrow list. Can be started with and excluded (pass the name of the variant) and will spawn in the name of the tower (TowerTheme) when spawn in towers is turned on.

### AddCustomArrowSpawn
Usage:
```
OopsArrowsModImports.AddCustomArrowSpawn(ArrowTypes Arrow, string StartVariant, string ExcludeVariant, string TowerTheme, string SpawnWith)
```
Description:
Adds the arrow type Arrow to the custom arrow list. Can be started with and excluded (pass the name of the variant) and will spawn in the name of the tower (TowerTheme) when variant SpawnWith (pass the name of the Variant) is on.