Example for updating VRE images names. 
(Deb8-\<MainComponent\>-Docker -> \<MainComponent-x.y.z\>)  
```shell
kamaki image list | grep -i "deb8" #get relevant guids
```
    f64a11dc-97bd-44cb-a502-6c141cc42bfa Deb8-Redmine-Docker
    b1ae3738-b7b3-429e-abef-2fa475f30f0b Deb8-Mediawiki-Docker
    d6593183-39c7-4f64-98fe-e74c49ea00b1 Deb8-Drupal-Docker

```shell
kamaki image modify f64a11dc-97bd-44cb-a502-6c141cc42bfa --name Redmine-3.0.4
kamaki image modify b1ae3738-b7b3-429e-abef-2fa475f30f0b --name Mediawiki-1.2.4
kamaki image modify d6593183-39c7-4f64-98fe-e74c49ea00b1 --name Drupal-7.3.7
```
This updates the internal image names.  
Finally modify the actual image filenames on pithos://images/ to match the internal name (both file and metadata).