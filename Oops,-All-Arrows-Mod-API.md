# Oops, All Arrows Mod API
Looking for content? Go Here: https://github.com/CoolModder/Towerfall-Redemption/wiki/Oops,-All-Arrows-Mod 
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
TODO