Note: not everything is documented here

## Ability Slot (arg0)
Everything slot related will be different, but the changes is for a good reason.
Instead of spamming the config with same abilities but different slots, now you can do them all at once!

| Slot        | Type                                            |
| :----       | :---:                                           |
| 000000000   | None, revert to generic rage (0b10)             |
| 000000001   | Life loss                                       |
| 000000010   | generic rage                                    |
| 000000100   | default charge                                  |
| 000001000   | < unused >                                      |
| 000010000   | weighdown                                       |
| 000100000   | player killed                                   |
| 001000000   | boss killed                                     |
| 010000000   | boss stabbed                                    |
| 100000000   | boss market gardened                            |

Now if we want to create a special ability that activate during life loss, weigh down and when player is killed.
```
"Ability: Something"
{
	"slot"	"110001"   /// 100000 | 10000 | 1
		           /// player killed | weighdown | life loss		
}
```

Note: Same thing is considered with "sound_ability"
```
"sound_ability"
{
	"1"		"PATH1"
	"slot1"		"101"	/// 100 | 1
		           	/// default charge | life loss		
}
```

## Ability Section
If you did notice, if didn't have to use "abilityXYZ" as a key. 
And let's be real, it's annoying the fact that you have to enumerate every ability from 1 to N
With VSH2, as long as your ability start with "Ability" or "ability" and have an unique key, it should work just fine!
```
"Ability: Something"
{
	/// ....
}
"ability: Some other thing"
{
	/// ....
}
"ability12999955"
{
	/// ....
}
```

## ConfigMap's Special Enumeration
Check [This Section](https://github.com/VSH2-Devs/Vs-Saxton-Hale-2/wiki/Using-ConfigMap-(Tutorial)), since it's already well explain by Nergal.
```
"download"
{
	"<enum>"  "PATH"
	"<enum>"  "PATH2"
	"<enum>"  "PATH3"
}
///"download"
///{
///	"1"  "PATH"
///	"2"  "PATH2"
///	"3"  "PATH3"
///}
```