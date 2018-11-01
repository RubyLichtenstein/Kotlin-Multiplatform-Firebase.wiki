## Introduction.

### Kotlin targets
- JVM
- JS
- Native

#### Kotlin Native
//TODO

##### Why Kotlin/Native?

Kotlin/Native is primarily designed to allow compilation for platforms where virtual machines are not desirable or possible, for example, embedded devices or iOS. It solves the situations when a developer needs to produce a self-contained program that does not require an additional runtime or virtual machine.
 
###### Target Platforms
Kotlin/Native supports the following platforms:

- iOS (arm32, arm64, emulator x86_64)
- MacOS (x86_64)
- Android (arm32, arm64)
- Windows (mingw x86_64)
- Linux (x86_64, arm32, MIPS, MIPS little endian)
- WebAssembly (wasm32)

## Kotlin Multiplatform

##### Multiplatform projects are an experimental feature in Kotlin 1.2 and 1.3. All of the language and tooling features described in this document are subject to change in future Kotlin versions.
 
##### sharing code between platforms. With support for JVM, Android, JavaScript, iOS, Linux, Windows, Mac and even embedded systems like STM32, 

#### How it works

Overall, multiplatform is not about compiling all code for all platforms. This model has its obvious limitations, and we understand that modern applications need access to unique features of the platforms they are running on. Kotlin doesn't limit you to the common subset of all APIs in the world. Every component can share as much code as needed with others but can access platform APIs at any time through the expect/actual mechanism provided by the language.

#### Platform-Specific Declarations - expected/actual mechanism 

##### Why not interfaces? 

- All implementatinos are known at compile time. 
- Simpler inmplementation - no factory or DI. 
- Interface dose not have constractors. 
- Top level and extintion functions.

##### Common module.
- Cannot referance any platform spsific code.
- Can only have kotlin code. 
- Can only depend on other Kotlin common module or libraris. 

### Multiplatform Architecture.
