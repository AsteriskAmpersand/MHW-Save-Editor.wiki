# General Save Structure  
## General Remarks  
The save is blowfish encrypted, the key is "xieZjoe#P2134-3zmaghgpqoe0z8$3azeq".  
The save stores its own checksum. The Checksum is SHA1 from position 64 to the end.  
The save stores the steam id of the player's account. To load someone else's save you need to edit the steam ID to yours.
## Structure
```
struct SaveFile
{
    Header header;
    Data[0x04] data;
    byte[0x08] padding;
};
```
```
struct  Header {
    UInt32 signature;
    UInt32 unknown;
    UInt32 unknown;
    Byte[0x14] dataHash;
    UInt64 dataSize;
    UInt64 steamID;
    Byte[0x10] padding;
};    
```
```
struct  data {
    UInt64[0x04] sectionIndex;
    Controls sectionControls;
    Unknown sectionUnknown;
    SaveSlots sectionSaves;
    Byte[0x08] padding;
};
```
### Sections
Sections follow a generic structure but have widely varying section contents.
```
struct section {
    UInt32 signature;
    UInt32 unknown;
    UInt64 sectionSize;
    SectionContents sectionData;
        }
```
```
struct Options
{
	blob         unknown[0x08];
	
	enum soundOutputDevice {         // Def: 0
		TV_Display = 0,
		Home_Theatre = 1,
		Headphones = 2
	};
	enum dynamicRange {              // Def: 1
		Wide_Range = 0,
		Mid_Range = 1,
		Narrow_Range = 2
	};
	enum _3dAudio {                   // Def: 1
		On = 0,
		Off = 1
	};
	BYTE         voiceVolume;        // 0-100
	BYTE         bgmVolume;          // 0-100
	BYTE         soundEffectVolume;  // 0-100
	blob         unknown[0x02];
	enum textLanguage {
		Japanese = 0,
		English = 1,
		French = 2,
		Spanish = 3,
		German = 4,
		Italian = 5,
		Korean = 6,
		Traditional_Chinese = 7,
		Russian = 10,
		Polish = 11,
		Portuguese_Brazil = 21,
		Arabic = 22
	};
	enum voiceLanguage {             // When set to 0, can set voiceLanguageB to 1 for Monster Hunter Language
		Japanese = 0,
		English = 1,
		French = 2,
		Spanish = 3,
		German = 4,
		Italian = 5
	};
	enum subtitles {                 // Def: 0
		On = 0,
		Off = 1
	};
	enum voiceLanguageB {
		Normal = 0,
		MonsterHunter = 1
	};
	enum voiceChat {                 // Def: 0
		On = 0,
		Off = 1
	};
	enum subtitleTextSize {          // Def: 0
		Default = 0,
		Large = 1
	};
	enum hudHelpTextSize {           // Def: 0
		Default = 0,
		Large = 1
	};
	enum confirmationButton {        // Def: 0
		A = 0,
		B = 1
	};
	blob         unknown[0x10];
	FLOAT        brightness;         // 1.2-3.2, Def: 2.2
	blob         unknown[0x0C];
	
	enum DLCTYPE DLCOwned[0x0100];
	blob                unknown[0x1C8];
};
```
```
struct saveSlot
{
    ULONG   unknown;
    struct saveSlot {
        UCHAR               hunterName[0x40];
        ULONG               hunterRank;
        ULONG               zeni;
        ULONG               researchPoints;
        ULONG               hunterXP;
        ULONG               playTime_s;
        blob                unknown[0x04];
        struct H_APPEARANCE hunterAppearance;
        struct P_APPEARANCE palicoAppearance;
        struct GUILDCARD    hunterGC;
        struct GUILDCARD    sharedGC[100];
        
        blob                unknown[0x019e36];
        struct itemLoadouts {
            struct loadout {
                UCHAR        loadoutName[0x20];
                blob         unknown[0x0248];
                struct       shortcuts {
                    UCHAR        shortcutName[0x20];
                    struct items {
                        ULONG        categoryID;
                        ULONG        entryID;
                        ULONG        unknown;
                    }[8];
                }[04];
            }[0x38];
            UBYTE        itemLoadoutSort[0x38];
        };
        blob                unknown[0x08];
        struct itemPouch {
            struct items {
                ULONG        itemID;
                ULONG        itemQty;
            }[24];
            struct ammo {
                ULONG        itemID;
                ULONG        itemQty;
            }[16];
            blob         unknown[0x0100];
            struct special {
                ULONG        itemID;
                ULONG        itemQty;
            }[4];
        };
        struct itemBox {
            struct items {
                ULONG        itemID;
                ULONG        itemQty;
            }[200];
            struct ammo {
                ULONG        itemID;
                ULONG        itemQty;
            }[200];
            struct materials {
                ULONG        itemID;
                ULONG        itemQty;
            }[800];
            struct decorations {
                ULONG        itemID;
                ULONG        itemQty;
            }[200];
        };
        struct EQUIPMENT equipmentSlot[1000];
        blob                unknown[0x2449c];
        struct investigations {
            blob         investigation[0x2A];
        }[250];
        blob                unknown[0x0FB9];
        struct equipLoadout {
            ULONG           slotID;
            UCHAR           loadoutName[256];
            ULONG           WeaponIndex;
            ULONG           HelmetIndex;
            ULONG           TorsoIndex;
            ULONG           ArmsIndex;
            ULONG           CoilIndex;
            ULONG           FeetIndex;
            ULONG           CharmIndex;
            ULONG           Mantle1Index;
            ULONG           Mantel2Index;
            ULONG           WeaponDecosId1;
            ULONG           WeaponDecosId2;
            ULONG           WeaponDecosId3;
            ULONG           HelmetDecosId1;
            ULONG           HelmetDecosId2;
            ULONG           HelmetDecosId3;
            ULONG           TorsoDecosId1;
            ULONG           TorsoDecosId2;
            ULONG           TorsoDecosId3;
            ULONG           ArmsDecosId1;
            ULONG           ArmsDecosId2;
            ULONG           ArmsDecosId3;
            ULONG           CoilDecosId1;
            ULONG           CoilDecosId2;
            ULONG           CoilDecosId3;
            ULONG           FeetDecosId1;
            ULONG           FeetDecosId2;
            ULONG           FeetDecosId3;
            ULONG           Unknown[27];
            ULONG           CharmDecosIndex1;
            ULONG           CharmDecosIndex2;
            ULONG           CharmDecosIndex3;
            ULONG           Mantle1DecosIndex1;
            ULONG           Mantle1DecosIndex2;
            ULONG           Mantle1DecosIndex3;
            ULONG           Mantle2DecosIndex1;
            ULONG           Mantle2DecosIndex2;
            ULONG           Mantle2DecosIndex3;
            ULONG           BitMaskForCustomColours;
            ULONG           BitMaskForRainbow;
            ULONG           RGBHead;
            ULONG           RGBTorso;
            ULONG           RGBArms;
            ULONG           RGBCoil;
            ULONG           RGBWholeSet;
	    ULONG           Unknown;
        }[0x70];
        blob                unknown[0x6521];
        enum DLCTYPE        DLCClaimed[256];
        blob                unknown[0x1D5];
        enum isSlotActive {
            False = 0,
            True = 1
        };
        blob                unknown[0x2887];
    }[0x03];
	blob    empty[0x31DCCC];
};
```