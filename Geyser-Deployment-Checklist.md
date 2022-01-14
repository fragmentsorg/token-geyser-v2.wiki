For each geyser check the following:

* Verify the staking and reward tokens

* Verify the universal vault template whitelist

* Proxy admin: Controls the geyser contract's upgradability
   - Proxy admin should be owned by the authorized owner
   - `getProxyAdmin` on the proxy admin should point to itself
   - `getProxyImplementation(proxy)` should point to the proxy implementation 

* Power switch:
   - Power switch should be owned by the authorized owner 
   - Power controller should point to the authorized owner 

* Ownership:
   - Geyser should be owned by the authorized owner 
   - Geyser registry should be owned by the authorized owner (ownership is transferred back to from the deployer after deployment)