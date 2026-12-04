---
name: unity-api-lookup
description: Verify Unity API signatures, namespaces and deprecations with the unity-api MCP instead of guessing.
trigger: always_on
---

# Unity API Lookup (unity-api MCP)

Use the `unity-api` MCP tools to verify Unity API usage instead of guessing. **Do not hallucinate signatures.**
This is critical because you are working in a modern Unity 6 environment.

| When                                              | Tool                       | Example                                                        |
|---------------------------------------------------|----------------------------|----------------------------------------------------------------|
| Unsure about a method's parameters or return type | `get_method_signature`     | `get_method_signature("UnityEngine.Tilemaps.Tilemap.SetTile")` |
| Need the `using` directive for a type             | `get_namespace`            | `get_namespace("SceneManager")`                                |
| Want to see all members on a class                | `get_class_reference`      | `get_class_reference("InputAction")`                           |
| Searching for an API by keyword                   | `search_unity_api`         | `search_unity_api("async load scene")`                         |
| Checking if an API is deprecated                  | `get_deprecation_warnings` | `get_deprecation_warnings("FindObjectOfType")`                 |

**Rules:**

- Before writing a Unity API call you haven't used in this conversation, verify the signature with `get_method_signature`.
- Before adding a `using` directive, verify with `get_namespace` if unsure.
- Covers: all UnityEngine/UnityEditor modules, Input System, Addressables.
- Does NOT cover: DOTween, VContainer, Newtonsoft.Json (third-party).
- An empty result means "not indexed", never "does not exist". Fall back to the installed Editor's own docs (`<Editor install>/Editor/Data/Documentation/en/ScriptReference/`, the install folder shown in Unity Hub; pages named by fully-qualified member) — they also carry constraints a signature omits.
