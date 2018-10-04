

```cs
 protected override bool TryCastShot()
        {
            bool flag = base.TryCastShot();
            if (flag && base.CasterIsPawn)
            {
                base.CasterPawn.records.Increment(RecordDefOf.ShotsFired);
            }
            //WeaponBuff
            CompBuffManager weaponBuffManager = EquipmentSource.GetComp<CompBuffManager>();
            if(weaponBuffManager !=null)
            {
                NegativeRecoilProperties prop = verbProps as NegativeRecoilProperties;

                NegativeRecoilWeaponBuff negativeRecoilWeaponBuff = weaponBuffManager.FindWithName(prop.gunBuffName) as NegativeRecoilWeaponBuff;
                if(negativeRecoilWeaponBuff==null)
                {
                    negativeRecoilWeaponBuff = new NegativeRecoilWeaponBuff(prop.gunBuffName, prop.gunMaxLevel, prop.gunDuration, prop.gunAddtional, EquipmentSource, EquipmentSource);
                    weaponBuffManager.AddBuff(negativeRecoilWeaponBuff);
                }
                else
                {
                    negativeRecoilWeaponBuff.AddLevel(1);
                }

                NegativeRecoilPawnBuff negativeRecoilPawnBuff = weaponBuffManager.FindWithName(prop.pawnBuffName) as NegativeRecoilPawnBuff;
                if (negativeRecoilPawnBuff == null)
                {
                    negativeRecoilPawnBuff = new NegativeRecoilPawnBuff(prop.pawnBuffName, prop.pawnMaxLevel, prop.pawnDuration, prop.pawnAddtional, EquipmentSource, CasterPawn);
                    weaponBuffManager.AddBuff(negativeRecoilPawnBuff);
                }
                else
                {
                    negativeRecoilPawnBuff.AddLevel(1);
                }
            }
            return flag;
        }
```