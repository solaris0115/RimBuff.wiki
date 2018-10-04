먼저 발사 과정을 살펴봅시다.  

림월드에서 대부분의 총기는 **Verb_Shoot.TryCastShot()**를 통해 수행이 됩니다.  
조준이 완료되면 Verb.WarmupComplete()를 통해 **TryCastShot()**가 호출됩니다.  
기존의 총기 발사 역활을 그대로 하되 추가적으로 네거티브 리코일 버프를 부여할 새로운 Verb_Shoot을 준비해야합니다.  


### Verb_Shoot_NegativeRecoil 

```cs
public class Verb_Shoot_NegativeRecoil : Verb_LaunchProjectile
    {
        #region Fields		
        protected override int ShotsPerBurst
		{
			get
			{
				return this.verbProps.burstShotCount;
			}
        }
        #endregion

        #region Public Methods
        public override void WarmupComplete()
        {
            base.WarmupComplete();
            Pawn pawn = currentTarget.Thing as Pawn;
            if (pawn != null && !pawn.Downed && base.CasterIsPawn && base.CasterPawn.skills != null)
            {
                float num = (!pawn.HostileTo(this.caster)) ? 20f : 170f;
                float num2 = this.verbProps.AdjustedFullCycleTime(this, base.CasterPawn);
                base.CasterPawn.skills.Learn(SkillDefOf.Shooting, num * num2, false);
            }
        }
        #endregion

        #region Protected Methods
        protected override bool TryCastShot()
        {
            bool flag = base.TryCastShot();
            if (flag && base.CasterIsPawn)
            {
                base.CasterPawn.records.Increment(RecordDefOf.ShotsFired);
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