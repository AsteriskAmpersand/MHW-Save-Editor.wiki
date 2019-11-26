```
struct saveSlot {
    UChar[0x40]            hunterName;
    UInt32                 hunterRank;
    UInt32                 zeni;
    UInt32                 researchPoints;
    UInt32                 hunterXP;
    UInt32                 playTime_s;
    byte[0x04]             unknown;
    hunterAppearance       hunterAppearance;
    palicoAppearance       palicoAppearance;
    Guildcard              hunterGC;
    Guildcard[100]         sharedGC;
    byte[0x019e36]         unknown;
    itemLoadoutStructure   loadouts
    byte[0x08]             unknown;
    itemPouch              pouch;
    itemBox                box;
    equipmentSlot[1000]    equipmentList;
    byte[0x2449c]          unknown;
    investigations[250]    investigationList;
    byte[0x0FB9]           unknown;
    equipLoadout[0x70]     loadouts;
    Byte[0x6521]           unknown;
    USHORT[256]            DLCClaimed;//DLCType
    byte[0x1D5]            unknown;
    bool                   SlotActive;
    byte[0x2887]           unknown;
};
```
```
struct equipLoadout {
    UInt32     slotID;
    UChar[256] loadoutName;
    UInt32     WeaponIndex;
    UInt32     HelmetIndex;
    UInt32     TorsoIndex;
    UInt32     ArmsIndex;
    UInt32     CoilIndex;
    UInt32     FeetIndex;
    UInt32     CharmIndex;
    UInt32     Mantle1Index;
    UInt32     Mantle2Index;
    UInt32     WeaponDecosId1;
    UInt32     WeaponDecosId2;
    UInt32     WeaponDecosId3;
    UInt32     HelmetDecosId1;
    UInt32     HelmetDecosId2;
    UInt32     HelmetDecosId3;
    UInt32     TorsoDecosId1;
    UInt32     TorsoDecosId2;
    UInt32     TorsoDecosId3;
    UInt32     ArmsDecosId1;
    UInt32     ArmsDecosId2;
    UInt32     ArmsDecosId3;
    UInt32     CoilDecosId1;
    UInt32     CoilDecosId2;
    UInt32     CoilDecosId3;
    UInt32     FeetDecosId1;
    UInt32     FeetDecosId2;
    UInt32     FeetDecosId3;
    UInt32[27] Unknown;
    UInt32     CharmDecosIndex1;
    UInt32     CharmDecosIndex2;
    UInt32     CharmDecosIndex3;
    UInt32     Mantle1DecosIndex1;
    UInt32     Mantle1DecosIndex2;
    UInt32     Mantle1DecosIndex3;
    UInt32     Mantle2DecosIndex1;
    UInt32     Mantle2DecosIndex2;
    UInt32     Mantle2DecosIndex3;
    UInt32     BitMaskForCustomColours;
    UInt32     BitMaskForRainbow;
    UInt32     RGBHead;
    UInt32     RGBTorso;
    UInt32     RGBArms;
    UInt32     RGBCoil;
    UInt32     RGBWholeSet;
    UInt32     Unknown;
}
```
```
struct itemLoadoutStructure {
    itemLoadout[0x38] loadoutList
    UBYTE             itemLoadoutSort[0x38];
};
```
```
struct itemLoadout {
    UCHAR             loadoutName[0x20];
    blob              unknown[0x0248];
    struct shortcuts {
        UCHAR         shortcutName[0x20];
        struct items {
            ULONG     categoryID;
            ULONG     entryID;
            ULONG     unknown;
        }[8];
    }[04];
}[0x38];
```
```
struct itemPouch {
    itemSlot[24]      items;
    itemSlot[16]      ammo;
    itemSlot[800]     materials;
    itemSlot[4]       special;
};
```
```
struct itemBox {
    itemSlot[200]     items;
    itemSlot[200]     ammo;
    itemSlot[800]     materials;
    itemSlot[200]     decorations;
};
```
```
struct itemSlot {
    ULONG     itemID;
    ULONG     itemQty;
}
```
```
struct hunterAppearance {
    ULONG     makeup2Color;
    FLOAT     makeup2PosX;
    FLOAT     makeup2PosY;
    FLOAT     makeup2SizeX;
    FLOAT     makeup2SizeY;
    FLOAT     makeup2Glossy;
    FLOAT     makeup2Metallic;
    ULONG     makeup2Type;
    ULONG     makeup1Color;
    FLOAT     makeup1PosX;
    FLOAT     makeup1PosY;
    FLOAT     makeup1SizeX;
    FLOAT     makeup1SizeY;
    FLOAT     makeup1Gloss;
    FLOAT     makeup1Metallic;
    ULONG     makeup1Type;
    ULONG     leftEyeColor;
    ULONG     rightEyeColor;
    ULONG     eyebrowColor;
    ULONG     facialHairColor;
    BYTE      eyeWidth;
    BYTE      eyeHeight;
    UBYTE     skinColorX;
    UBYTE     skinColorY;
    UBYTE     age;
    UBYTE     wrinkles;
    BYTE      noseHeight;
    BYTE      mouthHeight;
    ULONG     gender;
    UBYTE     browType;
    UBYTE     faceType;
    UBYTE     eyeType;
    UBYTE     noseType;
    UBYTE     mouthType;
    UBYTE     eyebrowType;
    UBYTE     eyelashLength;
    UBYTE     facialHairtype;
    UCHAR     unused[4];
    ULONG     hairColor;
    ULONG     clothingColor;
    USHORT    hairType;
    UBYTE     clothingType;
    UBYTE     voice;
    ULONG     expression;
};
```
```
struct palicoAppearance {
    ULONG     patternColor1;
    ULONG     patternColor2;
    ULONG     patternColor3;
    ULONG     furColor;
    ULONG     leftEyeColor;
    ULONG     rightEyeColor;
    ULONG     clothingColor;
    FLOAT     furLength;
    FLOAT     furThickness;
    UBYTE     patternType;
    UBYTE     eyeType;
    UBYTE     earType;
    UBYTE     tailType;
    USHORT    voiceType;
    USHORT    voicePitch;
};
```