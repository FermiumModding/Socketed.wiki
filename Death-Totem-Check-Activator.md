### Activator Type: _Death Totem Check_

This activator activates its effect on EntityLivingBase::checkTotemDeathProtection, where vanilla checks for vanilla totems in the hands of the entity when they are about to die. It is a single entity activator, so both player and other will be the player entity, there is no other entity involved. 

This will only protect players, not other entities. 

This activator uses a CancelEventCallback enabling effects to cancel the death via the callback. If the death is cancelled, the players health will be set to 1 in order to avoid bugs with 0 or negative HP.