# Strategia Strategies

Strategia supports the following top-level nodes:
* STRATEGY (this is a stock strategy)
* STRATEGY_LEVEL_EXPAND (this gets expanded into one STRATEGY node for each level)
* STRATEGY_BODY_EXPAND (this gets expanded into one STRATEGY node for each Celestial Body specified by the id node)
  * _**Hardcoding warning!**_ The list of ids that can be supplied is hardcoded to the base Strategia config, specifically (MoonProgram, PlanetaryProgram, GasGiantProgram, ImpactorProbes, FlyByProbes).  If id is unset (or set to anything but these values), a node will be generated for each  celestial body.  Let me know if you need something with more smarts here.

## STRATEGY nodes

This is the stock strategy node, and Strategia doesn't do too much special with these.  The following is a sample STRATEGY node:

```
STRATEGY
{
    author = Nightingale
    name = MyStrategyName

    // Basic text fields
    title = My Strategy
    desc = Something interesting about the strategy

    // Which department will this strategy be shown under 
    department = Finances

    // Icon for the strategy 
    icon = Strategia/icons/AstronautTrainingProgram

    // I don't remember what this does, set it to the strategy name
    groupTag = AstronautTrainingProgram

    // Min/max durations (for stock these set a range based on the sliders)
    minLeastDuration = 600
    maxLeastDuration = 600
    minLongestDuration = 1200
    maxLongestDuration = 1600

    // Strategy costs/requirements    
    requiredReputation = 100
    initialCostFunds = 100
    initialCostReputation = 0.0
    initialCostScience = 0.0

    // Whether there is a slider or not, and how many steps there are    
    hasFactorSlider = False
    factorSliderDefault = 0.10
    factorSliderSteps = 3

    // The EFFECT node is the "meat" of the strategies, you need at least one (see more below).
    EFFECT
    {
        ...
    }
}
```

## STRATEGY_LEVEL_EXPAND
This will expand your config into a number of different strategies (based on the factorSliderSteps).  A STRATEGY_LEVEL_EXPAND strategy follows the same format as the stock STRATEGY node, with the additional feature of automated expansion.  Any attribute in the config node (either in the strategy or effects) can be specified/overridden for each level.  For example, any of the following can be used to set the strategy's initial costs:

```
// Sets the initial costs to 100
initialCostFunds = 100

// Sets the initial costs to 100, 200, 300 for levels 1, 2 and 3
initialCostsFunds
{
    1 = 100
    2 = 200
    3 = 300
}

// NOTE: This can also be used to override for only some levels
// Sets the initial costs to 100, 100, 300 for levels 1, 2 and 3
initialCostFunds = 100
initialCostsFunds
{
    3 = 300
}
```

## STRATEGY_BODY_EXPAND
The STRATEGY_BODY_EXPAND strategy is similar to STRATEGY_LEVEL_EXPAND, except the expansion happens for Celestial Bodies instead of levels.  The id attribute is used to specify the bodies:
* MoonProgram: All bodies that orbit the homeworld (unless a mod has changed the homeworld to not orbit the sun, in which case it is all of the other children of the body the homeworld orbits).
* PlanetaryProgram: All bodies with a solid surface that orbit the sun (other than the homeworld)
* GasGiantProgram: All bodies without a solid surface that orbit the sun
* ImpactorProbes: All bodies with a solid surface that are not moons of the homeworld
* FlyByProbes: All bodies that orbit the sun (other than the homeworld)
* **any other value**: All bodies, including the homeworld

Within text fields, the following strings will automatically be expanded:
* $body - The Celestial body's name ("Mun")
* $theBody - The Celestial body's display name ("the Mun")
* $theBodies - The Celestial body and it's orbiting bodies ("Kerbin, the Mun and Minmus")
* $childBodies - The orbiting bodies of the Celestial body ("the Mun and Minmus")
* $childBodyCount - The number of orbiting bodies as a roman numeral

Similar to STRATEGY_LEVEL_EXPAND, different values can be specified for strategy/effect attributes for each body:
```
title = The $body Program
title
{
    Moon = The Apollo Program
}
```

# Effect nodes
TODO - needs more documentation.  The most important one is going to be the ContractEffect.  Here's an example from Strategia:
```
    EFFECT
    {
        name = ContractEffect

        // The contract type tied to the strategy
        contractType = STG_ImpactorProbes

        synopsis = Impact probes on three different celestial bodies.
        completedMessage = You've successfully smashed some probes, and made science in the process!
        failureMessage = Your space program has failed to smash enough probes!

        advanceFunds = 250000.0
        rewardReputation = 100
        rewardFunds = 250000

        failureReputation = 500
        failureFunds = 1500000
    }
```

There are a number of Strategia-specific expressions that can be added to the contract, but at a minimum there should be a check that the parent strategy is active:
```
    DATA
    {
        type = StrategiaStrategy
        requiredValue = true
        title = The pre-requisite strategy must be taken

        strategy = ActiveStrategies().Where(s => s.contractType() == @name).First()
    }
```