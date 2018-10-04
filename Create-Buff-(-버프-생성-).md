먼저 발사 과정을 살펴봅시다.  

림월드에서 대부분의 총기는 **Verb_Shoot.TryCastShot()**를 통해 수행이 됩니다.  
조준이 완료되면 

```cs
 public class NegativeRecoilWeaponBuff : Buff
    {
        #region Fields
        public float additionalGunAccuracy = 1.02f;
        #endregion

        #region Constructors
        public NegativeRecoilWeaponBuff() { }
        public NegativeRecoilWeaponBuff(string uniqueName,int maxLevel,float duration,float additional,ThingWithComps caster,ThingWithComps target)
        {
            this.uniqueName = uniqueName;
            uniqueID = uniqueName + GetHashCode();
            this.maxLevel = maxLevel;
            this.duration = GenTicks.SecondsToTicks(duration);
            this.additionalGunAccuracy = additional;
            this.caster = caster;
            this.target = target;

            currentLevel = 1;
            currentDuration = 0;
            innerElapseTick = 0;
        }
        #endregion

        #region Public Methods
        public override void AddLevel(int level)
        {
            base.AddLevel(level);
            OnRefresh();
        }
        public override void Tick(int interval)
        {
            if (duration <= currentDuration)
            {
                currentDuration = 0;
                OnDurationExpire();
            }
            currentDuration += interval;
        }
        public override void OnRefresh()
        {
            currentDuration = 0;
        }
        public override void OnDurationExpire()
        {
            currentLevel -= 1;
            OnRefresh();
            if (currentLevel <= 0)
            {
                owner.RemoveBuff(this);
            }
        }

        public override void ExposeData()
        {
            base.ExposeData();
            Scribe_Values.Look<float>(ref additionalGunAccuracy, "additionalGunAccuracy");
        }
        #endregion
    }
```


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