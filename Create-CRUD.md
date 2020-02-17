//adicionei no arquivo /routes/api.php as seguintes linhas....


//Routes for Item
Route::/middleware('auth:api')->/post('item', 'ItemController@store');
Route::/middleware('auth:api')->/patch('item/{id}', 'ItemController@update');
Route::/middleware('auth:api')->/delete('item/{id}', 'ItemController@destroy');
Route::get('item', 'ItemController@index');
Route::get('item/{id}', 'ItemController@show');





