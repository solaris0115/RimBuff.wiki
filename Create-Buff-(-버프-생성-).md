먼저 발사 과정을 살펴봅시다.   
  
림월드에서 대부분의 총기는 **Verb_Shoot.TryCastShot()** 를 통해 수행이 됩니다.  
조준이 완료되면 Verb.WarmupComplete()를 통해 **TryCastShot()** 가 호출되고 여러 조건검사를 마친 뒤 탄환을 생성하여 목표물을 향해 쏩니다.  
이때 우리는 발사라는 행위, 즉 탄환을 생성을 마치고 목표물을 향해 날아가도록 하는 행위 뒤에 버프를 부여해야합니다.  

따라서 기존의 총기 발사 역활을 그대로 하고 추가적으로 네거티브 리코일 버프를 부여할 새로운 Verb_Shoot을 준비해야합니다.  

### Verb_Shoot_NegativeRecoil 
`Verb_Shoot_NegativeRecoil`에 `Verb_Shoot`을 상속하고 버프를 부여하는 기능을 추가합니다.  

```cs
public class Verb_Shoot_NegativeRecoil : Verb_Shoot
{
    //발사 트리거
    protected override bool TryCastShot()
    { 
        base.TryCastShot();//기본 기능
    }
}
```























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