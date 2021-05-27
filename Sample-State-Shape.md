```javascript
{
	entities: {
		users: {
			12: {
				id: 12,
				username: "leonefan68"
			},
			18: {
				id: 18,
				username: "dyspepticdrunk112"
			},
			21: {
				id: 21,
				username: "thisisnotaphotograph"
			}
		}
		films: {
			223: {
				id: 223,
				title: "Keoma",
				releaseYear: 1976,
				studio: "Uranos Cinematografica",
				languages: "English, Italian",
				country: "Italy",
				blurb: "From the twilight era of spaghetti western films, Keoma combines contemporary filmmaking innovations with classic genre tropes"
			}
		},
		people: {
			503: {
				id: 503,
				name: "Franco Nero",
				birthDate: 1941
			},
			201: {
				id: 201,
				name: "Woody Strode",
				birthDate: 1914,
				deathDate: 1994
			},
			1122: {
				id: 1122,
				name: "Enzo G. Castellari",
				birthDate: 1938
			}
		},
		filmCrew: {
			2310: {
				id: 2310,
				filmId: 223,
				personId: 503,
				position: "actor",
				role: "Keoma"
			},
			2412: {
				id: 2412,
				filmId: 223,
				personId: 201,
				position: "actor",
				role: "George"
			}
			2423: {
				id: 2423,
				filmId: 223,
				personId: 1122,
				position: "director"
			}
		},
		reviews: {
			837: {
				id: 837,
				userId: 12,
				filmId: 223,
				rating: 5.0,
				watched: true,
				liked: true,
				title: "The Best Western You've Never Heard Of",
				body: "Anyone who's ever bothered learning a thing or two about westerns..."
			},
			6095: {
				id: 6095,
				userId: 18,
				filmId: 223,
				rating: 3.5,
				watched: true,
				liked: true,
			},
			7188: {
				id: 7188,
				userId: 21,
				filmId: 223,
				watched: true,
				liked: false
			}
		},
		comments: {
			
		},
		likes: {
			7112: {
				id: 7112,
				userId: 18,
				reviewId: 837
			},
			7299: {
				id: 7299,
				userId: 21,
				reviewId: 837
			}
		},
		lists: {
			211: {
				id: 211,
				userId: 21,
				title: "The Underdogs: Great Films You Might Have Missed"
			}
			666: {
				id: 666,
				userId: 18,
				title: "My Top 100 Films",
				body: "Should be self-explanatory. I've been ranking movies since I was five years old, and I've always wanted to hammer out a definitive ranking that I could stick to..."
			}
		},
		listElements: {
			8331: {
				id: 8331,
				listId: 211,
				filmId: 223,
				ord: 123
			},
			9055: {
				id: 9055,
				listId: 666,
				filmId: 223,
				ord: 56
			}
		}
	},
	ui: {
		currentPage: filmDisplay,
		loading: false,
		modal: true
	},
	errors: {
		login: ["Invalid username/password combination"],
		newReviewForm: ["Review should not be blank"]
	},
	session: {
		currentUserId: 23
	}
}
```