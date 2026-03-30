# SOURCES.md

## Obtaining the GKI Base Kernel
To obtain the GKI (Generic Kernel Image) base kernel, you can follow these instructions:

1. **Clone the Kernel Source**:
   ```bash
   git clone https://android.googlesource.com/kernel/common.git
   cd common
   ```
   Replace `common` with the appropriate kernel repository for your device.

2. **Checkout the GKI Tag**:
   ```bash
   git checkout <gki-tag>
   ```
   Replace `<gki-tag>` with the specific GKI version you want to use.

3. **Build the Kernel**:
   Follow the build instructions specific to your kernel repo.

## Obtaining the Peridot Device Tree
The device tree for the Peridot can be obtained using the following steps:

1. **Clone the Device Tree Repository**:
   ```bash
   git clone https://github.com/YourOrg/peridot-device-tree.git
   cd peridot-device-tree
   ```

2. **Checkout the Specific Branch**:
   ```bash
   git checkout <branch-name>
   ```
   Replace `<branch-name>` with the desired branch corresponding to your kernel version.

## Obtaining HyperOS 3 Vendor Modules
Vendor modules for HyperOS 3 can be downloaded through:

1. **Visit HyperOS's Official Page**:
   Access the vendor module repository directly at [HyperOS Official Repository](https://hyperos.example.com).

2. **Clone the Vendor Module Repo**:
   ```bash
   git clone https://github.com/hyperos/vendor-modules.git
   cd vendor-modules
   ```
   Replace the URL with the actual repository URL.

3. **Follow Integration Instructions**:
   Check the `README.md` within the cloned vendor modules repository for detailed integration instructions.

## Other Resources
- [Kernel Documentation](https://www.kernel.org/doc/html/latest/)
- [Android Documentation](https://source.android.com/docs)

---  
*Created on: 2026-03-30 17:49:19 UTC*