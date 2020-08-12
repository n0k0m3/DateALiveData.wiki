```
function BattleUtils.calcuHurt(srcHero,tarHero,hurtData,hitedBdboxs)
--     print(DMTypeAddTab)
-- print(DMTypeSubTab)
--     print(DMAttrAddTab)
-- print(DMAttrSubTab)

    local value_0          = 0
    local value_1          = 1
    local value_0point0001 = 0.0001
-- Box("aaaa")
    local damageType    = hurtData.damageType
    local damageAttr    = hurtData.damageAttr
    local hurtType      = BattleUtils.hurtType(damageType,srcHero,tarHero,hurtData)
    --弱点攻击
    local weakness  , point  = tarHero:isWeakness(srcHero,hitedBdboxs,damageAttr)
    -- dump(weakness)
    -- dump(point)
    -- dump("-------------------------------")
    -- print("hurtType------------",hurtType)
    local srcProperty   = srcHero:getProperty()
    local tarProperty   = tarHero:getProperty()
    local srcAtk        = srcProperty:getValue(eAttrType.ATTR_ATK)
    local srcDMAdd      = srcProperty:getValue(eAttrType.ATTR_DMADD)
    local tarDMSub      = tarProperty:getValue(eAttrType.ATTR_DMSUB)
    local srcHAdd       = srcProperty:getValue(eAttrType.ATTR_HADD_PER) + BattleUtils.getExtendHurtValue(eAttrType.ATTR_HADD_PER,hurtData)
    local tarHSub       = tarProperty:getValue(eAttrType.ATTR_HSUB_PER)
    local srcDMAddRatio = srcProperty:getValue(eAttrType.ATTR_DMADD_PER)
    local tarDMSubRatio = tarProperty:getValue(eAttrType.ATTR_DMSUB_PER) + BattleUtils.getExtendTargetValue(eAttrType.ATTR_DMSUB_PER,hurtData)
    --扩展伤害减免
    local tarDMSubRatioEx = tarProperty:getValue(eAttrType.ATTR_DMSUB_RATIO_EX)
    if tarDMSubRatioEx > 9900 then 
        tarDMSubRatioEx = 9900
    elseif tarDMSubRatioEx < 0 then 
        tarDMSubRatioEx = 0
    end
    local hurtScale     = hurtData.hurtScale*value_0point0001
        -- local hurtScale     = hurtData.hurtScale
    -- dump({"hurtScale:",hurtScale,value_0point0001})
--    攻击方的所属伤害类型加成-受击方的所属伤害类型减免+
--    攻击方的所属伤害属性加成-受击方的所属伤害属性减免+
    local srcDMTypeAdd  = value_0
    local tarDMTypeSub  = value_0
    --技能基础类型伤害加成
    local srcDMTypeAddBase  = value_0

    local srcDMAttrAdd  = value_0
    local tarDMAttrSub  = value_0
    --生物类型伤害加成
    local srcBodyTypeAdd  = __getBodyTypeAdd(srcProperty,tarHero:getBodyType(),hurtData)
    --生物类型伤害减免
    local tarBodyTypeSub  = __getBodyTypeSub(tarProperty,tarHero:getBodyType())

    if damageType ~= value_0 then
        srcDMTypeAdd  = __getDMTypeAdd(srcProperty,damageType) --srcProperty:getValue(damageType)
        tarDMTypeSub  = __getDMTypeSub(tarProperty,damageType) --tarProperty:getValue(damageType + 100)

        srcDMTypeAddBase  = __getDMTypeAddTabBase(srcProperty,damageType)
        --print("DMType:["..srcDMTypeAdd..","..tarDMTypeSub.."]")
    end
    -- print("DMType:["..srcDMTypeAdd..","..tarDMTypeSub.."]",damageType)
    if damageAttr ~= value_0 then
        srcDMAttrAdd = BattleUtils.getDMAttrAdd(srcProperty,damageAttr) --srcProperty:getValue(damageAttr)
        tarDMAttrSub = BattleUtils.getDMAttrSub(tarProperty,damageAttr) --tarProperty:getValue(damageAttr + 100)
        -- print("DMAttr:["..srcDMAttrAdd..","..tarDMAttrSub.."]")
    end


--------新伤害计算公式
    local tarDefRatio = BattleUtils.getExtendTargetValue(eAttrType.ATTR_DEF_RATIO,hurtData)
    local tarDef  = tarProperty:getValue(eAttrType.ATTR_DEF)  --目标防御

    if tarDefRatio ~= 0 then 
        tarDef = tarDef + tarProperty:getBaseValue(eAttrType.ATTR_DEF)*tarDefRatio*0.0001
    end 

    local hurtValue = value_0
    local critAdd   = value_1 --暴击增伤
    local monsterAdd  = value_1 --怪物增伤
    local hurtInfo = {hurtType = hurtType, hurtValue=value_0 ,weakness = weakness ,point = point}
    if hurtType == eHurtType.DODGE  then--闪避
        --不计算伤害 buff不生效
        return hurtInfo
    elseif hurtType == eHurtType.PARRY  then--格挡
        --不计算伤害 buff生效
        return hurtInfo
    elseif hurtType == eHurtType.PUGONG then
        --普通伤害
        critAdd = value_1
    elseif hurtType == eHurtType.SKILL then
        --技能伤害
        critAdd = value_1
    elseif hurtType == eHurtType.PREICE then
        --穿透目标防御值按照0计算-->修改为防御力的0.5倍
        if tarDef >= 0 then
            tarDef = tarDef*0.5
        end
    elseif hurtType == eHurtType.CRIT then
        -- 普通伤害*（1+暴击加成）
        critAdd = 1.5 + (srcHAdd - tarHSub)*value_0point0001
    elseif hurtType == eHurtType.CRIT_PREICE then
        if tarDef >= 0 then
            tarDef = tarDef*0.5
        end
        critAdd = 1.5 + (srcHAdd - tarHSub)*value_0point0001
    end
    --怪物类型
    local tarMonsterType = tarHero:getMonsterType()
    if tarMonsterType == eMonsterType.MT_NORMAL  then
        --对精英怪伤害加成
        local _srcDMAdd = srcProperty:getValue(eAttrType.ATTR_DMADD_NORMAL) + BattleUtils.getExtendHurtValue(eAttrType.ATTR_DMADD_NORMAL,hurtData)
        monsterAdd = value_1 + _srcDMAdd*value_0point0001
    elseif tarMonsterType == eMonsterType.MT_ELITE then
        --对精英怪伤害加成
        local _srcDMAdd = srcProperty:getValue(eAttrType.ATTR_DMADD_ELITE) + BattleUtils.getExtendHurtValue(eAttrType.ATTR_DMADD_ELITE,hurtData)
        monsterAdd = value_1 + _srcDMAdd*value_0point0001
    elseif tarMonsterType == eMonsterType.MT_BOSS then
        --对Boss怪伤害加成
        local _srcDMAdd = srcProperty:getValue(eAttrType.ATTR_DMADD_BOSS) + BattleUtils.getExtendHurtValue(eAttrType.ATTR_DMADD_BOSS,hurtData)
        monsterAdd = value_1 + _srcDMAdd*value_0point0001
    end

    --减伤比
    local  dmSub = BattleUtils.defenseDecay(tarDef)
    -- 基础伤害=己方攻击*减伤比
    srcAtk = srcAtk*dmSub  + srcDMAdd - tarDMSub
    srcAtk = math.max(srcAtk,value_1)
-- 单属性伤害=（基础伤害*技能伤害比例）*（1+技能增伤-技能减伤）*
-- （1+属性增伤-属性减伤）*（1+类型增伤-类型减伤）*（1+精英增伤）*
-- （1+暴击增伤-暴击减伤）


    local hurtValue = srcAtk * hurtScale *
    (value_1 + (srcDMTypeAdd  - tarDMTypeSub)*value_0point0001) *
    (value_1 + srcDMTypeAddBase*value_0point0001) *
    (value_1 + (srcDMAttrAdd  - tarDMAttrSub)*value_0point0001) *
    (value_1 + (srcBodyTypeAdd- tarBodyTypeSub)*value_0point0001)*
    (value_1 + (srcDMAddRatio - tarDMSubRatio)*value_0point0001)*
    monsterAdd*critAdd*(value_1- tarDMSubRatioEx*value_0point0001)
    --穿透加层
    if hurtType == eHurtType.PREICE or
        hurtType == eHurtType.CRIT_PREICE then --BY龚老板
        local percentHurtAdd = srcProperty:getValue(eAttrType.ATTR_PREICE_ADD_PERCENT) + BattleUtils.getExtendHurtValue(eAttrType.ATTR_PREICE_ADD_PERCENT,hurtData)
        print("穿透伤害加成计算："..tostring(hurtValue).." 加成比："..tostring(percentHurtAdd))
        hurtValue = hurtValue *(1 + percentHurtAdd*value_0point0001)
    end

    --弱点伤加层计算
    if weakness then
        local weaknessHurtAdd = srcProperty:getValue(eAttrType.ATTR_WEAKNESS_ATTACK_PERCENT)
        hurtValue = hurtValue*(value_1 + weaknessHurtAdd*value_0point0001)
    end
    -- 1、霸体值存在时，角色减伤50% （废弃）
    -- 2、霸体值存在时，受到伤害时。霸体值按照受伤200%来扣除(在Hero处理) 
    hurtValue = math.max(math.ceil(hurtValue),value_1)
    
    if battleController.isNeedVerifyHurt() then
        BattleUtils.verifyHurt(srcHero,tarHero,hurtValue,hurtData,hurtType,weakness)
    end
    -- if srcHero:getRoleType() == 1 or srcHero:getRoleType()  == 4 then 
    --     hurtValue = hurtValue*20000
    -- else
    --     hurtValue = 10
    -- end
    local srcElementCfg =  TabDataMgr:getData("Restrain")[srcHero:getData().magicAttribute]
    local tarElementId = tarHero:getData().magicAttribute
    local refrainRate = 1
    if srcElementCfg then
        local magicUpData = TabDataMgr:getData("DiscreteData")[1100001].data
        
        for k ,v in pairs(srcElementCfg.underrestraint) do
            if v == tarElementId then
                refrainRate = magicUpData.magicDown/10000
                break
            end
        end
        
        for k ,v in pairs(srcElementCfg.Refrain) do
            if v == tarElementId then
                refrainRate = magicUpData.magicUp/10000
                break
            end
        end
        
    end
    hurtInfo.hurtValue = -hurtValue * refrainRate
    return hurtInfo
end
```