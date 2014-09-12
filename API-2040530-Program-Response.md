Your code must be able to process UTF-8 characters.

programID: 14 characters. Mandatory.

***

titles: array containing program titles. Mandatory.
* title120: 120 character description of the program. Mandatory.

***

episodeTitle150: 150 character episode title. Optional.

***

descriptions: array containing descriptions of the program. Optional.
* description100: array containing short description of the program. The description contained will have a maximum of 100 characters. Optional.
* description1000: array containing long description of the program. The description contained will have a maximum of 1000 characters. Optional. Consists of the following fields:
  * descriptionLanguage. Mandatory.
  * description: text containing description. Mandatory.

***

eventDetails: indicates the type of program. Optional.
Sport programs will have the following additional information:

Fields:
* venue100: location of the event
* teams: array containing the teams that are playing. Optional.
   * name - name of the team. Mandatory.
   * "isHome" - boolean indicating this team is the home team. Optional.
   * gameDate: YYYY-MM-DD. Optional.		

***

originalAirDate: YYYY-MM-DD. Optional.

***

genres: array of genres this program falls under. Optional.

***

metadata: key / value array of metadata about the program. Optional. Consists of the following fields:
* key - string indicating who is providing the information. Example: "Tribune"
* value: array consisting of:
  * season: string indicating the season number. Mandatory.
  * episode: string indicating the episode number. Optional.

***

showType: what sort of program is this. Optional.

***

contentAdvisory: array of advisories about the program, such as adult situations, violence, etc. Optional.

***

contentRating: array consisting of various rating boards' ratings. Optional. Consists of the following fields:
* body: name of the rating body. Mandatory.
* code: The rating assigned. Dependent on the rating body. Mandatory.

***

movie: array of information specific to a movie type. Optional, and only found with "MV" programIDs. Consists of the following fields:
* year: YYYY. The year the movie was released. Optional.
* duration: Duration (in integer seconds). Optional.
* qualityRating: an array of ratings for the quality of the movie. Optional. Consists of the following fields:
  * ratingsBody: string indicating whose opinion this is. Mandatory.
  * rating: string indicating the rating. Mandatory.
  * minRating: string indicating the lowest rating. Optional.
  * maxRating: string indicating the highest rating. Optional.
  * increment: string indicating the increment. Optional.

***

cast - array of cast members. Optional. Each cast member element consists of the following fields:
* personID: string for this person. Used to retrieve images.  Optional.
* nameID: string for this person. Used to differentiate people that have various names, such as due to marriage, divorce, etc. Optional. **Actors in adult movies will typically not have a personID or nameID.**
* name: string indicating the person's name. Mandatory.
* role: string indicating what role this person had. Mandatory.
* characterName: string indicating the name of the character this person played. Optional.
* billingOrder: string indicating billing order. Mandatory.

crew - array of crew members. Optional. Follows the same pattern as "cast".

***

recommendations - array of programs similar to this one that you may also enjoy. Optional. Each recommendation element consists of the following fields:
* programID: programID of the recommendation. Mandatory.
* title120: string indicating the name of the similar program. Mandatory.

***
	
hasImageArtwork: boolean indicating that there are images available for this program. Optional.	

***

md5: md5 hash value of the JSON. Mandatory.

# Example of a program response

## A standard "Episode"
```
{
    "programID": "EP000000211626",
    "titles": [
        {
            "title120": "20/20"
        }
    ],
    "eventDetails": {
        "subType": "Series"
    },
    "descriptions": {
        "description100": [
            {
                "descriptionLanguage": "en",
                "description": "The former executive chef of former Gov. Bob McDonnell; a mechanic shares secrets of auto-repair."
            }
        ],
        "description1000": [
            {
                "descriptionLanguage": "en",
                "description": "The former executive chef of former Gov. Bob McDonnell; a mechanic shares secrets of auto-repair; exaggerating the benefits of cosmetics; Oscar Pistorius\" ex-girlfriend, Samantha Taylor; a barista talks about dealing with difficult customers."
            }
        ]
    },
    "originalAirDate": "2014-09-12",
    "genres": [
        "Newsmagazine"
    ],
    "episodeTitle150": "True Confessions",
    "cast": [
        {
            "personId": "68086",
            "nameId": "68086",
            "name": "Elizabeth Vargas",
            "role": "Anchor",
            "billingOrder": "01"
        },
        {
            "personId": "107069",
            "nameId": "107069",
            "name": "David Muir",
            "role": "Anchor",
            "billingOrder": "02"
        }
    ],
    "crew": [
        {
            "personId": "268307",
            "nameId": "271888",
            "name": "David Sloan",
            "role": "Executive Producer",
            "billingOrder": "01"
        }
    ],
    "showType": "Series",
    "hasImageArtwork": true,
    "md5": "PnGUTfyw98uZMuZmvnZupg"
}
```
