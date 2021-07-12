How to get only file name in powershell

Get-ChildItem ./ -Directory



Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----         24/6/2021   6:01 PM                apply-facet-dialog
d-----         24/6/2021   6:01 PM                asset-detail
d-----         24/6/2021   6:01 PM                asset-list
d-----         24/6/2021   6:01 PM                assign-products-to-channel-dialog
d-----         24/6/2021   6:01 PM                collection-contents
d-----         24/6/2021   6:01 PM                collection-detail

Get-ChildItem ./ -Directory | format-table Name

Name
----
apply-facet-dialog
asset-detail
asset-list
assign-products-to-channel-dialog
collection-contents
collection-detail
