## Introduction.

### Kotlin targets
- JVM
- JS
- Native

#### KotlinJS

- Kotlin provides the ability to target JavaScript. It does so by transpiling Kotlin to JavaScript. The current implementation  targets ECMAScript 5.1 but there are plans to eventually target ECMAScript 2015 as well.

- this excludes the JDK and any JVM or Java framework or library used.

#### Client-side JS
- Interacting with DOM elements. Kotlin provides a series of statically typed interfaces to interact with the Document Object Model, allowing creation and update of DOM elements.

- Interacting with graphics such as WebGL. You can use Kotlin to create graphical elements on a web page using WebGL.

#### Server-side JS 
- Working with server-side technology. You can use Kotlin to interact with server-side JavaScript such as Node.js
you can convert TypeScript definitions from the Definitely Typed type definitions repository to Kotlin using the ts2kt tool. Alternatively, you can use the dynamic type to access any framework without strong typing.

#### [ts2kt](https://github.com/Kotlin/ts2kt)
- Converter of TypeScript definition files to Kotlin declarations

#### [Dynamic Type](https://kotlinlang.org/docs/reference/dynamic-type.html)

- Being a statically typed language, Kotlin still has to interoperate with untyped or loosely typed environments, such as the JavaScript ecosystem. To facilitate these use cases, the `dynamic` type is available in the language.

#### KotlinJS Interop.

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
