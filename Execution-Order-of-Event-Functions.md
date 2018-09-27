### CompBuffManager
#### AddBuff(Buff buff)
This is only way to add buff to ThingWithComp. Recommend initialization before adding.
```cs
NegativeRecoilWeaponBuff tempBuff= weaponBuffManager.FindWithName(prop.gunBuffName) as NegativeRecoilWeaponBuff;
if(tempBuff==null)
{
	tempBuff= new NegativeRecoilWeaponBuff(prop.gunBuffName, prop.gunMaxLevel, prop.gunDuration, prop.gunAddtional, EquipmentSource, EquipmentSource);
	weaponBuffManager.AddBuff(tempBuff);
}
else
{   ...   }
```
#### RemoveBuff
#### Tick
### Buff
#### OnCreate
#### OnDestroy

#### Tick
#### OnIterate
#### OnDurationExpire

#### OnRefresh


<img src="https://github.com/jhjjgu0115/RimBuff/blob/master/ect/Execution%20Order%20of%20Event%20Functions.png?raw=true">