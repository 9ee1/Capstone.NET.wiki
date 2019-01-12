# Capstone.NET
Capstone.NET is a .NET Core and a .NET Framework binding for the [Capstone disassembly framework](http://www.capstone-engine.org). It is written in C#, supports Capstone 4, and has a friendly and simple type safe API that is ridiculously easy to learn and quick to pick up. This Wiki will help you get started with Capstone.NET:

## [[How To; Customize Instructions' Mnemonic|How To; Customize Instructions' Mnemonic]]
Often, you might be interested in customizing disassembled instructions' mnemonic. Learn more by reading this topic.

## How To: Disassemble Binary Code Iteratively
### [[Overview|How To; Disassemble Binary Code Iteratively#overview]]
Often, you might be interested in disassembling binary code in an iterative fashion, 1 instruction at a time. Iterative disassembling allows you to disassemble small ranges of binary code 1 instruction at a time, inspect the disassembled instruction, and make a decision to whether disassemble the next instruction or break out of the disassembly loop early without wasting resources. Learn more by reading this topic.

### [[Caveats|How To; Disassemble Binary Code Iteratively#caveats]]
Deferred, or lazy, disassembling of binary code sounds great on paper, but it is not without its caveats. Learn more by reading this topic.

### [[Comparison With Capstone|How To; Disassemble Binary Code Iteratively#comparison-with-capstone]]
Internally, Capstone.NET uses Capstone's cs_disasm_iter() API to perform deferred disassembling of binary code. However, you won't gain all the benefits of Capstone's cs_disasm_iter() API due to Capstone.NET's managed nature. Learn more by reading this topic.

## How To: Use Diet Mode
### [[Overview|How To; Use Diet Mode#overview]]
Capstone supports a build option called _Diet Mode_ to minimize its size when it is build. If a Capstone library is build with _Diet Mode_ enabled, some Capstone APIs and structure fields are unsupported and in some cases return undefined results if they are used. Learn more by reading this topic.

### [[Checking if Diet Mode is Enabled|How To; Use Diet Mode#checking-if-diet-mode-is-enabled]]
You can determine whether _Diet Mode_ is enabled or not using the static property `CapstoneDisassembler.IsDietModeEnabled`. Some additional classes also define an instance property `IsDietModeEnabled` that can help you determine whether _Diet Mode_ is enabled or not. Learn more by reading this topic.

### [[Irrelevant Operations When Diet Mode is Enabled|How To; Use Diet Mode#irrelevant-operations-when-diet-mode-is-enabled]]
Some operations are unsupported when _Diet Mode_ is enabled. Learn more by reading this topic.

## How To: Use Skip Data Mode to Handle Data
### [[Overview|How To; Use Skip Data Mode to Handle Data#overview]]
Often, you might be interested in detecting, and possibly handling, when an invalid, or broken, instruction is encountered. Most of the time, when an invalid instruction is encountered it is because data is mixed-in in the binary code that is being disassembled. Learn more by reading this topic.

### [[Disassembling With Skip Data Mode Disabled|How To; Use Skip Data Mode to Handle Data#disassembling-with-skip-data-mode-disabled]]
Learn the effects of data when you disassemble with _Skip Data Mode_ disabled by reading this topic.

### [[Disassembling With Skip Data Mode Enabled|How To; Use Skip Data Mode to Handle Data#disassembling-with-skip-data-mode-enabled]]
Learn the effects of data when you disassemble with _Skip Data Mode_ enabled by reading this topic.

### [[Disassembling With Skip Data Mode Enabled and a Callback|How To; Use Skip Data Mode to Handle Data#disassembling-with-skip-data-mode-enabled-and-a-callback]]
Learn the effects of data when you disassemble with _Skip Data Mode_ enabled and a custom callback by reading this topic.

### [[Customizing Skipped Data Instructions' Mnemonic|How To; Use Skip Data Mode to Handle Data#customizing-skipped-data-instructions-mnemonic]]
When _Skip Data Mode_ is enabled, a disassemble operation returns skipped data instructions along with valid instructions. A skipped data instruction's mnemonic is assigned a default value by Capstone. You can however override this value. Learn more by reading this topic.