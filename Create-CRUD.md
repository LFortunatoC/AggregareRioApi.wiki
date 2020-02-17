//adicionei no arquivo /routes/api.php as seguintes linhas....


//Routes for Item
Route::/middleware('auth:api')->/post('item', 'ItemController@store');
Route::/middleware('auth:api')->/patch('item/{id}', 'ItemController@update');
Route::/middleware('auth:api')->/delete('item/{id}', 'ItemController@destroy');
Route::get('item', 'ItemController@index');
Route::get('item/{id}', 'ItemController@show');

// Digitar no terminal

php artisan serve


//Configurar o POST para test

https://drive.google.com/open?id=1ZsEqFLS_feX1ekSjq529uKi9a4YcI4dC




