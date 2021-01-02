[Home](home)

----------

# Conventions #

## Project structure and build conventions ##

Project is built using CMake, but the idea is, that it should be straight-forward
and easy to migrate to other build system. For this:

* C++ file extentions: cxx and hxx
* All cxx files in "src" directory must be compiled and linked together.
  If at some point we need platform dependent code we will see, how to handle
  it, but most likely have platform-specific "src" directories, like src-win
  or src-x.
* All headers should be included with just file name (without relative path).
  This means, that all subdirectories of "src" should be include-directories.
* All headers (and source files) must have unique name within project even if
  in different subdirectories or modules (at some point we will split the
  source base to modules).
* We don't use symlinks or hadrlinks.
* For all qt ".ui" files corresponding C++ files should be generated with uic
  and they should be added to the project, compiled and linked normally.
* For now we don't use any defines, except maybe DEBUG, which is automatically
  defined in Debug configuration. If the neccessity comes, which we cannot resolve
  we can reconsider. The idea is, that we never need to pass any defines as compiler
  command line options.


## Code style ##

* We don't use tabs!!!
* 4-whitespaces indentation.
* We don't use namespaces (except unnamed namespace for class private implementations).
* Alignment to words on the previous line may be considered acceptable in certain cases.
* All global symbols (class names, constants, functions etc.) must have prefix `Dmw` (or `dmw`).
* We don't use macros (except maybe header guards - I did not decide yet). Of course use of
  external macros is allowed - this we cannot control.
* Header guards or `#pragma once`? I did not decide yet. If header guards are used, they must
  use file-name (including casing) with dot replaced by underscore, e.g.
```C++
#ifndef DmwMyClass_hxx
#define DmwMyClass_hxx
//...
#endif // DmwMyClass_hxx
```
* We mostly use java-style code. Example below illustrates this and some other aspects:

```C++
DmwSomeClass const & dmwSomeGlobalFunction(
    DmwArgumentClass & firstArgument, 
    DmwOtherClass const & secondArgument,
    char const * const someStringArgument
) {
    // ... Implementation goes here
}
```

Also acceptable:

```C++
DmwSomeClass const & dmwSomeGlobalFunction(
    DmwArgumentClass       &       firstArgument, 
    DmwOtherClass    const &       secondArgument,
    char             const * const someStringArgument
) {
    // ... Implementation goes here
}
```

Example of class declaration:

```C++
class DmwMainWindow : public QMainWindow
{
    Q_OBJECT

public:
    DmwMainWindow();
    ~DmwMainWindow() override;

private slots:
    virtual void slotExit();

private:
    void create3dText();

private:
    Ui_DmwMainWindow * ui;
};
```

----------
[Home](home)