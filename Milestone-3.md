### Domain Group Policy: Wallpaper

* Create a shared folder under the domain: `Server Manager -> File and Storage Services -> Shares ->  Right click & New Share -> \\\dc1-group4.group4.local\Wallpaper`
* Add the wallpaper jpg file to the folder
* In Active Directory: `Create a new OU called Wallpaper Deploy -> Add mgmt1, w1, w2, and Group Four user to Wallpaper Deploy`
* In Group Policy Management: `Navigate to Wallpaper Deploy and create a new group policy called Deploy WP -> Edit the GP -> User Configuration -> Administrative Templates -> Desktop -> Open Desktop Wallpaper -> Specify the location of the wallpaper jpg file -> Apply`
* On w1, w2, and mgmt1: `gpupdate /force` & `gpresult /Scope Computer /v`