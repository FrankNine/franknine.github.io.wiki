如果程式在 Editor 或是 Mono Build 沒有問題，出 IL2CPP 卻有問題，尤其是在 Deserialization 突然出錯，很有可能是 IL2CPP 的 [Managed code stripping](https://docs.unity3d.com/Manual/ManagedCodeStripping.html) 機制把有實際用到的類別剔除了。

當 ProjectSettings `Managed Stripping Level` 設置在 `Medium` 以上，只在泛型宣告出現沒有 new 使用的類別，例如從 Json deserialize：
```csharp
namespace GameCode
{
    public class DTO
    {
        public int Value;

        public void Method() { }
    }

    internal class Test
    {
        private void Start()
        {
            var dto = Newtonsoft.Json.JsonConvert.DeserializeObject<DTO>("{\"Value\" : 5}");
            UnityEngine.Debug.Log(dto.Value);
        }
    }
}
```

會收到以下錯誤訊息：
```
Unable to find a constructor to use for type DTO. A class should either have a default constructor, one constructor with arguments or a constructor marked with the JsonConstructor attribute.
```

可以添加 `Preserve` 屬性解決 [Annotate roots using the Preserve attribute](https://docs.unity3d.com/Manual/ManagedCodeStripping.html#PreserveAttribute)：  
```csharp
namespace GameCode
{
    [assembly: Preserve]
    public class DTO
    {
        public int Value;

        [assembly: Preserve]
        public void Method() { }
    }

    internal class Test
    {
        private void Start()
        {
            var dto = Newtonsoft.Json.JsonConvert.DeserializeObject<DTO>("{\"Value\" : 5}");
            UnityEngine.Debug.Log(dto.Value);
        }
    }
}
```

或是使用 [link.xml](https://docs.unity3d.com/Manual/ManagedCodeStripping.html#LinkXMLAnnotation)
```xml
<linker>
  <assembly fullname="Assembly-CSharp" ignoreIfMissing="1">
    <type fullname="GameCode.*" preserve="all"/>
  </assembly>
</linker>
```

Assembly fullname 會受到 [Asmdef](https://docs.unity3d.com/Manual/ScriptCompilationAssemblyDefinitionFiles.html) 影響，可以在 `.cs` 的 Unity Inspector 裡看到：  
![](https://user-images.githubusercontent.com/1787738/180599298-856eef3e-86f2-4ad3-afc7-a8cc04259d00.png)


泰文的 `DateTime.ToString` 可能出錯也和 Striping 有關記錄在[語系問題](
https://github.com/FrankNine/franknine.github.io/wiki/%E8%AA%9E%E7%B3%BB%E5%95%8F%E9%A1%8C#datetimetostring-%E5%9C%A8%E6%B3%B0%E6%96%87%E5%90%83-exception)


## UPM
* 經實驗推測 UPM 裡的程式 Striping level 會提升到 `Medium`且無法修改
* UPM package 無法套用 `link.xml`
  * https://forum.unity.com/threads/while-custom-package-need-a-link-xml.727460/#post-4856627
  * https://forum.unity.com/threads/the-current-state-of-link-xml-in-packages.995848/#post-6545491
