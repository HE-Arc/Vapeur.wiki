| Route | Contrôleur | Méthode | Verbe HTTP |
| --- | --- | --- | --- |
| / | GameController | index | GET |
| games.create | GameController | create | GET |
| games.show | GameController | show | GET |
| games.edit | GameController | edit | GET |
| games.store | GameController | store | POST |
| games.update | GameController | update | PUT |
| games.destroy | GameController | destroy | DELETE |
| genres.index | GenreController | index | GET |
| genres.show | GenreController | show | GET |
| favoris.index | FavorisController | index | GET |
| favoris.update | FavorisController | update | PUT |
| favoris.destroy| FavorisController | destroy | DELETE |
| about | AboutController| index | GET |
| login | UserController | login | GET |
| loginInput | UserController | loginInput| POST |
| register | UserController | register | GET |
| registerInput | UserController | registerInput | POST |
| logout | UserController | logout | GET |

Route::resource('games', GameController::class);
Route::resource('genres', GenreController::class);
Route::resource('favoris', FavorisController::class);
