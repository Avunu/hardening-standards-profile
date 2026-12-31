# hardening-standards-profile

Avunu's choices for the security rules that
[nix-hardening](https://github.com/Avunu/nix-hardening) checks, as plain data: which
values are allowed, whether a failing rule only reports or stops the build, and each
accepted deviation with who decided it and when to look again.

The rules and the checks are in nix-hardening. Each layer of the stack ships them turned
off; a site, or a layer's own tests, turns them on with this file.

```nix
inputs.hardening-profile = {
  url = "github:Avunu/hardening-standards-profile";
  flake = false;
};

# in a NixOS module list that already holds nix-hardening.nixosModules.default
(nix-hardening.lib.fromProfile "${hardening-profile}/profile.toml")
```

**Never name a client or a private address here.**
