# List

List all available blueprints.

```typescript
const blueprints: Blueprint[] | null = await Blueprints.list();

console.log('Blueprints:', blueprints);
```

### Result
An Array of [`Blueprint`](Blueprint.md) objects.
```typescript
Blueprint {
    id:         '1708532954162',
    version:    '4627700e78ffc8ff8ea3dc5b0d68df4ede6229471ddb59625c2709ddc019243d',
    name:       'PROD-DefaultPortal',
    thumbnails: [
      '[BB_PREFIX]/glacier/preApprovedThumbnails/fallback-abea2685.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_MP_01-ab6fbd7c.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_MP_02-961ae7f8.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_MP_03-2fac4c8f.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_MP_04-66df560b.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_MP_05-58cedadf.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_MP_06-c9ec4349.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Mrktg_01-64b27e79.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Mrktg_02-de3eff5e.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Mrktg_03-f3651899.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Mrktg_04-3ea223f2.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Mrktg_05-2326006c.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Mrktg_06-9c65d756.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Mrktg_07-b7cc3a7a.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Mrktg_08-2ad67f69.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Mrktg_09-10df4570.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Mrktg_10-9f490a5b.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Mrktg_11-da239009.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Mrktg_12-cf8cf78d.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Mrktg_13-81963f38.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Mrktg_14-5249b592.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_RG_01-7d6e750f.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_RG_02-61f2a47b.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_01-1d8a93e2.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_02-302b2312.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_03-f0382e0c.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_04-3e7e268e.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_05-7783ca9e.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_06-967bc149.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_07-d4d675d5.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_08-9d2b3e0d.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_09-8da460f2.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_10-8db09967.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_11-0e4dd1fc.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_12-257c9832.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_13-a036f7f6.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_14-bb4e082b.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_15-be404739.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_16-3c4889eb.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_17-a54bf59f.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_18-a07c2217.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_19-e3c0357e.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_20-4d9a6941.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_21-52d8ea68.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_22-c2ff6b61.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_23-a0eada64.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_24-40584c6f.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_25-ef613166.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_26-ed1776f5.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_27-76336adc.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_28-8ee389f0.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_29-f25b2533.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_30-06071030.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_31-0dfa9c31.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_32-be0bbe24.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_33-f221f3ea.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_34-79879a41.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_35-8c6d8968.jpg',
      '[BB_PREFIX]/glacier/preApprovedThumbnails/Portal_Experience_Tile_Rvl_36-ead3640c.jpg'
    ],
    tags: [
      [Tag], [Tag], [Tag],
      [Tag], [Tag], [Tag],
      [Tag], [Tag], [Tag],
      [Tag], [Tag], [Tag],
      [Tag], [Tag], [Tag]
    ],
    settings: [
      [Option], [Option], [Option], [Option], [Option], [Option],
      [Option], [Option], [Option], [Option], [Option], [Option],
      [Option], [Option], [Option], [Option], [Option], [Option],
      [Option], [Option], [Option], [Option], [Option], [Option],
      [Option], [Option], [Option], [Option], [Option], [Option],
      [Option], [Option], [Option], [Option], [Option], [Option],
      [Option], [Option], [Option], [Option], [Option], [Option],
      [Option], [Option], [Option], [Option], [Option], [Option],
      [Option], [Option], [Option], [Option], [Option], [Option],
      [Option], [Option], [Option], [Option], [Option], [Option],
      [Option], [Option], [Option], [Option], [Option], [Option],
      [Option], [Option], [Option], [Option], [Option], [Option],
      [Option], [Option], [Option], [Option], [Option], [Option],
      [Option], [Option], [Option], [Option], [Option], [Option],
      [Option], [Option], [Option], [Option], [Option], [Option],
      [Option], [Option], [Option], [Option], [Option], [Option],
      [Option], [Option], [Option], [Option],
      ... 8 more items
    ]
  }
```