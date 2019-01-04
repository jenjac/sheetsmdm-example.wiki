## 1. Add a Bootstrap Package
To install a management tool such as Munki, you have to upload the package to micromdm.  Packages deployed using MDM must be signed.  You can sign packages during upload if you have a valid signing identity installed on your technician computer.
1. Upload a package using mdmctl  
   `mdmctl apply app -pkg ~/Downloads/munkitools-3.0.0.3333.pkg -sign "Developer ID Installer: name (myid)" -upload`

   Point to your own bootstrap package for the "-pkg" parameter, and replace the "-sign" parameter value with your installed signing identity.  
   You can omit the "-sign" parameter if your package is already signed.

## 2. Add Configuration Profiles
To push configuration profiles stored in the micromdm database to your clients, you must upload them.
1. Upload a configuration profile using mdmctl  
   `mdmctl apply profiles -f /path/to/MunkiSettings.mobileconfig`

## 3. Add an Auto Setup Admin Account User
## 4. Add a Blueprint
## 5. Add a DEP Profile
## 6. Add a DEP AutoAssigner