## This page is a work in progress

The LUA format is the standard format for adding cinematics. It's harder to write, but has a lot more control and features over the XML api. If you just want to add a simple cinematic to your map. I suggest [using the XML api](https://github.com/ThuverX/introcinematics/wiki/Creating-a-cinematic-using-the-XML-format).

# Attaching a cinematic to your map
To add cinematic data via the LUA api, you will need to hook LevelsTweakData.

`Hooks:PostHook(LevelsTweakData, "init", "CoolMapLevelsTweakData", function(self)`

And then add data under your maps `cine_data`. Aka `self.{MY_MAP_ID}.cine_data`

# Example
Lets take a look at the Watchdogs day 1 cinematic. The most advanced cinematic in the mod.
```lua
self.watchdogs_1.cine_data = {
        timeline = {
            [0] = {
                path = {Vector3(3615.73, 2846.4, 30),Rotation(-94.8047, 13,0)},
                fov = 30,
                easing = "easeOutQuad",
                units = {
                    ["player_truck"] = {
                        id = "introcinematics/units/watchdogs_1/str_vehicle_truck_boxvan/str_vehicle_truck_boxvan_player_edition",
                        position = Vector3(-2000, -16850, 0),
                        rotation = Rotation(0,0,0)
                    },
                    ["cop_car_1"] = {
                        id = "introcinematics/units/watchdogs_1/str_vehicle_car_police_washington/str_vehicle_car_police_washington",
                        position = Vector3(-2180, -16850, 100),
                        rotation = Rotation(0,0,0)
                    },
                    ["cop_car_2"] = {
                        id = "introcinematics/units/watchdogs_1/str_vehicle_car_police_washington/str_vehicle_car_police_washington",
                        position = Vector3(-2180, -16850, 100),
                        rotation = Rotation(0,0,0)
                    },
                    ["cop_car_3"] = {
                        id = "introcinematics/units/watchdogs_1/str_vehicle_car_police_washington/str_vehicle_car_police_washington",
                        position = Vector3(-2180, -16850, 100),
                        rotation = Rotation(0,0,0)
                    }
                },

                lights = {
                    ["cop_lights1"] = {
                        type = "omni|specular",
                        special = "cop_light",
                        color = Vector3(1,0,0),
                        position = Vector3(4380, 2330.69, 242.058),
                        far_range = 1000
                    },
                    ["cop_lights2"] = {
                        type = "omni|specular",
                        special = "cop_light",
                        color = Vector3(1,0,0),
                        position = Vector3(4380, 2330.69, 242.058),
                        far_range = 1000
                    },
                    ["cop_lights3"] = {
                        type = "omni|specular",
                        special = "cop_light",
                        color = Vector3(1,0,0),
                        position = Vector3(4380, 2330.69, 242.058),
                        far_range = 1000
                    }
                }
            },
            [27] = {
                effects = {
                    ["truck_floor"] = {
                        effect = "effects/payday2/particles/explosions/smoke_explosion/dark_smoke_big",
                        position = Vector3(4600,2400,10),
                        normal = Vector3(0,1,1)
                    }
                },
                shakers = {
                    ["truck_driveby"] = {
                        id = "whizby",
                        params = {0.5,0.1}
                    }
                }
            },
            [34] = {
                delete_effects = {
                    "truck_floor"
                },
                effects = {
                    ["cop_floor1"] = {
                        effect = "effects/payday2/particles/explosions/smoke_explosion/dark_smoke_big",
                        position = Vector3(4580,2400,5),
                        normal = Vector3(0,1,0.2)
                    }
                },
                shakers = {
                    ["cop_driveby1"] = {
                        id = "player_land",
                        params = {0.07,0.1}
                    }
                }
            },
            [43] = {
                delete_effects = {
                    "cop_floor1"
                },
                shakers = {
                    ["cop_driveby2"] = {
                        id = "player_land",
                        params = {0.07,0.1}
                    }
                }
            },
            [44.5] = {
                effects = {
                    ["cop_floor3"] = {
                        effect = "effects/payday2/particles/explosions/smoke_explosion/dark_smoke_big",
                        position = Vector3(4580,2400,-15),
                        normal = Vector3(0,1,0.1)
                    }
                },
                shakers = {
                    ["cop_driveby3"] = {
                        id = "player_land",
                        params = {0.07,0.1}
                    }
                }
            },
            [60] = {
                delete_lights = {
                    "cop_lights1",
                    "cop_lights2",
                    "cop_lights3"
                }
            },
            [100] = {
                path = {Vector3(3551.05, 2076.94, 30),Rotation(-94.8047, 7,0)},
                fov = 30
            }
        },
        update = [[
            self.mem.units["player_truck"]:set_position(Vector3(4600, 10000 *  (local_progress * 4.3) - 10000, -20 - math.sin(t*100000+24892) * 0.5))
            self.mem.units["cop_car_1"]:set_position(Vector3(4580, 10000 *  (local_progress * 4.2) - 2200 - 10000, -20 - math.sin(t*100000) * 0.2))
            self.mem.units["cop_car_2"]:set_position(Vector3(4380, 10000 *  (local_progress * 4.1) - 3200 - 10000, -20 - math.sin(t*100000+29823) * 0.2))
            self.mem.units["cop_car_3"]:set_position(Vector3(4580, 10000 *  (local_progress * 4) - 5200 - 10000, -20 - math.sin(t*100000+2913) * 0.2))
        
            if self.mem.special_lights["cop_lights1"] then
                self.mem.special_lights["cop_lights1"].light:set_position(Vector3(4580, 10000 *  (local_progress * 4.2) - 2200 - 10000, 300))
                self.mem.special_lights["cop_lights2"].light:set_position(Vector3(4580, 10000 *  (local_progress * 4.1) - 3200 - 10000, 300))
                self.mem.special_lights["cop_lights3"].light:set_position(Vector3(4580, 10000 *  (local_progress * 4) - 5200 - 10000,300))
            end
        ]],
        length = 15,
        __original = true,
        hideblackbars = false,
        hologram = {
            size = 400,
            rot = Rotation(-180,0,0),
            pos = Vector3(4886.33, 2330.69, 242.058),
            start = 18
        }
    }
```
I know this is a lot, you won't need most of it.

# Cine data
* `cine_data.timeline`: See [Timeline](#timeline)
* `cine_data.length`: the length of your animation in seconds. Needs to be as long or longer than your intro dialogue.
* `cine_data.__original`: **⚠️(DO NOT USE)⚠️** Reserved only for official animations created for the mod.
* `cine_data.hideblackbars`: Hides black bars from the cinematic, showing the entire screen.
* `cine_data.update`: See [Scripts](#scripts)
* `cine_data.hologram`: See [Hologram](#hologram-cine_datahologram)

# Timeline
The timeline is your main way of having timed events and camera movements.
It is a list of `timelinestages`. The stage's index is not in seconds, but rather a percentage of `cine_data.length`. (60 of 15 length = 9 seconds)
Note that not all of the stage components are required. If you only want to update the camera and not use anything else. You can!
## Timeline Stage
* `stage.path`: This is the location of the camera at this time. Being an list containing a `Vector3` and a `Rotation`.
* `stage.easing`: (Optional) See [XML `from` and `to`](https://github.com/ThuverX/introcinematics/wiki/Creating-a-cinematic-using-the-XML-format#from-and-to)
* `stage.fov`: (Optional) The field of view at this time.
* `stage.smooth_fov`: (Optional) Turns on field of view interpolation for this stage.

### Timeline stage: Units (`stage.units`)
#### There are huge caveats with this system, [read below](#unit-caveats).
This specifies a list of units to be spawned during this stage. Units are indexed by a unique name and saved into memory for later use.
* `unit.id`: The id of the unit.
* `unit.position`: The position of the unit.
* `unit.rotation`: The rotation of the unit.

### Timeline stage: Hide units (`stage.hide_units`)
A list of unit id's (numbers) to be hidden. Usually used to hide world units that are in the way of the cinematic.
Example:
```lua
hide_units = {
 103632,
 103085,
 103086,
 103643,
 103687,
 103591,
 103592,
 102129,
 103633
}
```
### Timeline stage: Unhide units (`stage.unhide_units`)
The reverse of `stage.hide_units`. Reveals previously hidden units by their unit id's.

### Timeline stage: Lights (`stage.lights`)
This specifies a list of lights to be spawned during this stage. Lights are indexed by a unique name and saved into memory for later use.
* `light.type`: The type of light
* `light.special`: (Optional) The special mode of the light, can be either `cop_light` (Like cop lights) or `beep` (Like C4 lights)
* `light.color`: The color of the light as a `Vector3` in range `0 - 1`. Meaning for normal use you will have to divide each component by 255.
* `light.far_range`: (Optional) Size of the light, aka how far it can reach.
* `light.near_range`: (Optional) Setting the near range will cause the light to only start emitting from a this distance.
* `light.multiplier`: (Optional) Light intensity multiplier.
* `light.spot_angle_end`: (Optional) The end of the spot angle. When using a spot light
* `light.position`: The position of the light.
* `light.rotation`: The rotation of the light.

### Timeline stage: Effects (`stage.effects`)
This specifies a list of effects to be spawned during this stage. Effects are indexed by a unique name and saved into memory for later use.
* `effect.effect`: The id of the effect.
* `effect.position`: The position of the effect.
* `effect.normal`: The normal direction of the effect.

### Timeline stage: Shakers (`stage.shakers`)
This specifies a list of screen shakers to be activated during this stage. Shakers are indexed by a unique name and saved into memory for later use.
* `shaker.id`: The type of the shaker.
* `shaker.params`: A list of shaker parameters. Amount depends on the type of shaker. But usually two. Example: `params = {0.6,0.04}`

A list of shaker types:
```
breathing
cash_opening
fire_weapon_kick
fire_weapon_rot
headbob
melee_hit
melee_hit_var2
player_bleedout_land
player_fall_damage
player_freefall
player_land
player_taser_shock
whizby
```

### Timeline stage: Stop Shakers (`stage.stop_shakers`)
A list of shaker indexes for shakers to be stopped. 
Example:
```lua
stop_shakers = {
 "trainfall"
}
```

### Timeline stage: Kill Shakers (`stage.kill_shakers`)
Same as stop shakers. Only does this stop the shaking imidiatly instead of fading out.

### Timeline stage: Delete Units (`stage.delete_units`)
A list of unit indexes for units to be deleted. 

### Timeline stage: Delete Lights (`stage.delete_lights`)
A list of light indexes for lights to be deleted. 

### Timeline stage: Delete Effects (`stage.delete_effects`)
A list of effect indexes for effects to be deleted.

### Timeline stage: Fading effects
A stage can start a fade in/out or be a black screen. (All optional)
* `stage.blackscreen`: Boolean value if a blackscreen should be shown from now on.
* `stage.fade_in`: Time in seconds for fade in length.
* `stage.fade_out`: Time in seconds for fade out length.

# Scripts
Intro Cinematics have the ability to run custom scripts for additional effects. Like moving objects or dialogue specific lengths.
These scripts can either be set per `stage` using `script`.
Or in `cine_data` using `update`. Where it will update every tick.
These scripts have access to the following variables: `self, timeline, stage, next_stage, local_progress, t, dt`.
* `self`: The Intro Cinematic Manager.
* `timeline`: The entire timeline data.
* `stage`: The current stage data.
* `next_stage`: The next stage data.
* `local_progress`: `0 - 1` progress of the cinematic.
* `t`: Time.
* `dt`: Deltatime.

You can also use the previously set memory variables. Like units, effects, etc. You can get them by the name you indexed them by earlier. Like this `self.mem.{type}[{index}]`. Example: `self.mem.units["boat"]`. Or you can use the `custom` type to define custom variables for saving during the cinematic. If needed you can also get the dialog metadata from `self.dialog_meta_data`.

# Hologram (`cine_data.hologram`)
Specifies the data for the hologram and text. For rotation use either `rot` or `align`, not both.
* `hologram.size`: Size of the hologram. ⚠️Watch out, this has its limits and can cut of text for long map names.
* `hologram.rot`: Rotation of the hologram as `Rotation`.
* `hologram.align`: Rotation of the hologram aligned to the camera. Allowed values: `billboard_x, billboard_y, billboard_both`
* `hologram.pos`: Position of the hologram as `Vector3`.
* `hologram.start`: Percentage of total length for when the hologram should appear. Usually above 50. (60 of 15 length = 9 seconds)

# Unit Caveats
Spawning custom units is not as easy as it sounds, because Payday 2 is a multiplayer game. That disables certain actions to prevent cheating and ruining other peoples matches. Because of this:
## ⚠️ALL SPAWNED UNITS MUST HAVE NETWORKING DISABLED⚠️
Spawning networked units. Will cause issues. Will have unexpected results. And will crash your game.
