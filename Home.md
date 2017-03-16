# Welcome to the GLFW3.NET wiki!

## 1. Introduction
The projects generates the bindings which are only half usable.
Reason for that is that the C-API uses headers from other API's which are not included in GLFW like OpenGL and Vulkan.
Therefore the bindings provide only names for the various unknown types, which can easily be changed to the type names from the binding you're using for OpenGL or Vulkan.

## 2. Usage
1. Change the type mappings for the extension bindings if it's needed (e.g SurfaceKHR is named in your Vulkan binding only Surface)
2. Build the project
3. Run the project
4. Use the generated bindings with your bindings of OpenGL or Vulkan