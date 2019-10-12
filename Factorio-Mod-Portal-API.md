Going to dump information I find about using the mod portal for Factorio. I'll probably need this for future reference.

***Querying Entire Mod List***

**API Endpoint:**
https://mods.factorio.com/api/mods

**Known Filters:**  
_q_  
_tags_   
_order_   
* alpha (Alphetically)
* update (Recently Updated)
* top (Most Downloaded)

_page_size_  
_page_  


## Example Return (no filters used)
```
{
pagination: {
   links: {
       next: "https://mods.factorio.com/api/mods?page=2",
       first: null,
       prev: null,
       last: "https://mods.factorio.com/api/mods?page=20"
    },
    page_count: 20,
    page_size: 25,
    page: 1,
    count: 488
},
results: [
    {
        ratings_count: 0,
        first_media_file: null,
        name: "20x20ArmorMK2",
        owner: "Neonit",
        license_flags: 599,
        updated_at: "2016-07-07 04:38:11.428179+00:00",
        latest_release: {
            id: 567,
            version: "0.0.3",
            game_version: "0.13",
            released_at: "2016-07-07T04:38:11.072086Z",
            download_url: "/api/downloads/data/mods/225/20x20ArmorMK2_0.0.3.zip",
            info_json: {
                title: "20x20 Slots on Power Armor MK2",
                description: "This mod extends the slots on power armor, from 10x10 to 20x20.",
                name: "20x20ArmorMK2",
                homepage: "nothing here!",
                version: "0.0.3",
                dependencies: [
                    "base >= 0.13.0"
                ],
                author: "Neonit",
                factorio_version: "0.13"
            },
            file_name: "20x20ArmorMK2_0.0.3.zip",
            file_size: 1411,
            downloads_count: 1679
        },
        current_user_rating: null,
        license_name: "MIT",
        tags: [ ],
        visits_count: 395,
        homepage: "nothing here!",
        summary: "This mod extends the slots on power armor, from 10x10 to 20x20.",
        license_url: "https://opensource.org/licenses/MIT",
        game_versions: [
            "0.13"
        ],
        id: 225,
        github_path: "",
        title: "20x20 Slots on Power Armor MK2",
        created_at: "2016-07-02 15:33:43.917442+00:00",
        downloads_count: 2151
    },
    {
        ...
    },
    ...
]
}
```

***Querying Single Mod***

**API Call:**
`https://mods.factorio.com/api/mods/${mod_name}` or `https://mods.factorio.com/api/mods/${mod_name}/full`

The full route seems to be required for getting the changelog or viewing dependencies of a version.