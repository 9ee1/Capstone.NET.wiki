# Overview
_Capstone.NET 1.x_ was first released almost 4 years ago in 2015. As much as I was happy with _Capstone.NET 1.x_, there were definitely some problems with it that did not become apparent until the first public release. It did not support the X64 runtime of _.NET Framework_, APIs that should have been marked as internal were marked as public, there was a dependency on a C library to help address structure alignment issues, some naming conventions deviated from _Capstone_, and not all of _Capstone's_ features were supported. I couldn't make any significant changes, that frankly bothered me personally, without breaking backwards-compatibility.

Now, 4 years later and with the release of _Capstone 4.x_, I figured I could take a chance in redesigning _Capstone.NET_ to address the concerns I had without, hopefully, destroying too much confidence in the project's stability. The result is _Capstone.NET 2.x_.

# A More Obvious Note on Backwards-Compatibility with Capstone.NET 1.x
_Capstone.NET 2.x_ is absolutely **NOT** backwards-compatible with _Capstone.NET 1.x_. The object model and public API are new and different and in-place upgrade by existing applications and libraries will break. Please do not upgrade until you are prepared to put in the effort to refactor your existing applications and libraries.

I want to apologize in advance for these breaking changes. I know how incredibly frustrating it can be to have a library you depend on introduce breaking changes but ultimately I feel the new code-base is much cleaner and will allow for easier integration moving forward.

For convenience, the latest version of _Capstone.NET 1.x_, [_Capstone.NET 1.2.2_](https://github.com/9ee1/Capstone.NET/tree/V1.2.2), is tagged on the repository and you can continue to reference it until you are ready to upgrade.

# So, What's New?
(+) **Capstone 4.x Support**: _Capstone.NET 2.x_ supports _Capstone 4.x_. It does not support any other major version of _Capstone_ so please don't try to use any other major version.

(+) **.NET Core 2.x and .NET Framework 4.x Support**: _Capstone.NET 2.x_ supports _.NET Core 2.x_ and _.NET Framework 4.x_.

(+) **X86 and X64 Support**: _Capstone.NET 2.x_ supports the X86 and X64 versions of _Capstone_ as well as the X86 and X64 runtimes of _.NET Core_ and _.NET Framework_.

(+) **Windows/Linux/MacOS Support**: With support for _.NET Core_, _Capstone.NET 2.x_ should support _Windows_, _Linux_, and _MacOS_. I have not tested on _Linux_ and _MacOS_ so please feel free to test on those operating systems and open a ticket if you encounter a problem.

(+) **No External Dependencies**: The dependency on the dreaded C library in _Capstone.NET 1.x_ is gone! Beginning with _Capstone.NET 2.x_ there are no more external dependencies, except obviously for _Capstone_.

(+) **Named Types**: _Capstone.NET 1.x_ used generic types with extremely large type definitions quite extensively. That is normally not an issue but types with extremely large type definitions are usually a burden, in terms of code readability, to work with. Beginning with _Capstone.NET 2.x_, even though generic types are still in use as abstract classes, there are named types that extend from them for easier code readability.

(+) **Consistent Naming Conventions**: _Capstone.NET 1.x_ had naming conventions for instructions, instruction groups, and registers that deviated from _Capstone's_ naming conventions. That is normally not an issue but a few folks raised concerns that it made it challenging to look up something in _Capstone_ and find its equivalent in _Capstone.NET_. Beginning with _Capstone.NET 2.x_, the same naming conventions as _Capstone_ are used to help address this challenge.