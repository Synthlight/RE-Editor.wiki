# Examples
A minimal example of just the function contents without the boilerplate around it:
```c#
var entryObject = file.rsz.GetEntryObject<App_user_data_ItemData>();
var entries     = entryObject.Values.Cast<App_user_data_ItemData_cData>(); // Because these files always wind up with lists of the base class `Ace_user_data_ExcelUserData_cData`.
foreach (var item in entries) {
    item.SellPrice = 0;
}
```

And the full file if you wanted to run it like this instead:
```c#
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.IO;
using System.Linq;
using RE_Editor.Common;
using RE_Editor.Common.Data;
using RE_Editor.Common.Models;
using RE_Editor.Constants;
using RE_Editor.Models;
using RE_Editor.Models.Enums;
using RE_Editor.Models.Structs;
using RE_Editor.Util;
using RE_Editor.Windows;

namespace RE_Editor.Mods;

public static class RuntimeEdits {
    public static void DoStuff(ReDataFile file) {
        var entryObject = file.rsz.GetEntryObject<App_user_data_ItemData>();
        var entries     = entryObject.Values.Cast<App_user_data_ItemData_cData>(); // Because these files always wind up with lists of the base class `Ace_user_data_ExcelUserData_cData`.
        foreach (var item in entries) {
            item.SellPrice = 0;
        }
    }
}
```

Both do the exact same thing.

# Boilerplate Code Wrapping
So long as your code doesn't start with `using` or `namespace`, it will be wrapped in boilerplate like so before it is run:
```c#
var fullCode = $$"""
                 using System;
                 using System.Collections.Generic;
                 using System.Diagnostics;
                 using System.IO;
                 using System.Linq;
                 using RE_Editor.Common;
                 using RE_Editor.Common.Data;
                 using RE_Editor.Common.Models;
                 using RE_Editor.Constants;
                 using RE_Editor.Models;
                 using RE_Editor.Models.Enums;
                 using RE_Editor.Models.Structs;
                 using RE_Editor.Util;
                 using RE_Editor.Windows;

                 namespace RE_Editor.Mods;

                 public static class RuntimeEdits {
                     public static void DoStuff(ReDataFile file) {
                 {{codeFragment}}
                     }
                 }
                 """;
```

You can add whatever methods you want, but the entry point will always be the static `DoStuff` method on the class `RE_Editor.Mods.RuntimeEdits`.