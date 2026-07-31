# About Hardware-enforced Stack Protection

[Hardware-enforced Stack Protection](https://learn.microsoft.com/en-us/windows-server/security/kernel-mode-hardware-stack-protection) is a security feature in Windows that may prevent executables from being ran through [USVFS](https://github.com/Modorganizer2/usvfs). It requires hardware that supports Intel Control-flow Enforcement Technology or AMD Shadow Stacks to work. Users with incompatible hardware will not experience any problems launching protected executables through Mod Organizer.

## How to disable Hardware-enforced Stack Protection for an executable

### As a developer

Compile the program using the [`/CETCOMPAT:NO` compiler flag](https://learn.microsoft.com/en-us/cpp/build/reference/cetcompat?view=msvc-170) or add the [`<CETCompat>false</CETCompat>` property](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/security#control-flow-enforcement-technology-shadow-stack-net-9) to the project file of your .NET application ([defaults to `true` since .NET 9](https://learn.microsoft.com/en-us/dotnet/core/compatibility/interop/9.0/cet-support)).

### As a user

1. Open the Windows Security app.
2. Navigate to **App & browser control** > **Exploit protection settings** > **Program settings**.

<img width="878" height="663" alt="Exploit protection settings" src="https://github.com/user-attachments/assets/9a4f659f-c0ae-4603-b808-4617a6538e5b" />

3. Click the plus button labeled "**Add program to customize**".

<img width="513" height="329" alt="Add program to customize" src="https://github.com/user-attachments/assets/90e15913-439d-42ac-be46-51b5ac57165e" />

4. Click **Choose exact file path** and select the executable in the file picker.
5. Scroll down to **Hardware-enforced Stack Protection**, check the **Override system settings** checkbox and ensure the toggle is set to **Off**.

<img width="488" height="196" alt="Override hardware-enforced Stack Protection" src="https://github.com/user-attachments/assets/529f680e-4e4e-432a-8c9b-875f62c1b50d" />

6. Click **Apply**.