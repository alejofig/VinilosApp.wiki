Se implementaron varias estrategias para evitar ANRs (Application Not Responding) en la aplicación. Una de ellas fue la utilización de caché en las consultas de información. Esto permitió almacenar en memoria local los datos consultados previamente, evitando así realizar múltiples solicitudes innecesarias al servidor.

Además, se emplearon corrutinas para manejar las solicitudes al API que implicaban la creación de nuevos recursos. Las corrutinas permitieron realizar estas solicitudes de forma asíncrona y sin bloquear el hilo principal de la aplicación, lo que mejoró el rendimiento y evitó posibles ANRs.

## Implementación de corrutinas

### Obtener artistas
```kotlin
suspend fun getArtists()= suspendCoroutine<List<Artist>>{ cont ->
        requestQueue.add(getRequest("musicians",
            { response ->
                val resp = JSONArray(response)
                val list = mutableListOf<Artist>()
                var item:JSONObject? = null
                for (i in 0 until resp.length()) {
                    item = resp.getJSONObject(i)
                    val artistAlbums = item.getJSONArray("albums")
                    val albums = mutableListOf<Album>()
                    for (j in 0 until artistAlbums.length()) {
                        val albumItem = artistAlbums.getJSONObject(j)
                        val album = Album(
                            albumId = albumItem.getInt("id"),
                            name = albumItem.getString("name"),
                            cover = albumItem.getString("cover"),
                            releaseDate = albumItem.getString("releaseDate"),
                            description = albumItem.getString("description"),
                            genre = albumItem.getString("genre"),
                            recordLabel = albumItem.getString("recordLabel"),
                            comments= null
                        )
                        albums.add(album)
                    }
                    val artist = Artist(
                        artistId = item.getInt("id"),
                        name = item.getString("name"),
                        image = item.getString("image"),
                        description = item.getString("description"),
                        birthDate = item.getString("birthDate"),
                        albums = albums
                    )
                    list.add(artist)
                }
                val sortedList = list.sortedBy { it.name } // Ordena la lista por nombre
                cont.resume(sortedList)
            },
            {
                cont.resumeWithException(it)
            }))
    }
```
### Obtener albums
```kotil
    suspend fun getAlbums() = suspendCoroutine<List<Album>>{ cont ->
        requestQueue.add(getRequest("albums",
            { response ->
                val resp = JSONArray(response)
                var item:JSONObject? = null
                val list = mutableListOf<Album>()
                for (i in 0 until resp.length()) {
                    item = resp.getJSONObject(i)
                    list.add(i, Album(albumId = item.getInt("id"),
                        name = item.getString("name"), cover = item.getString("cover"),
                        recordLabel = item.getString("recordLabel"), releaseDate = item.getString("releaseDate"), genre = item.getString("genre"), description = item.getString("description"), comments = getComments(item.getJSONArray("comments"))                   ))
                }
                cont.resume(list)
            },
            {
                cont.resumeWithException(it)
            }))
    }
 ```

### Obtener Coleccionistas
``` kotlin
    suspend fun getCollectors() = suspendCoroutine<List<Collector>>{ cont ->
        requestQueue.add(getRequest("collectors",
            { response ->
                val resp = JSONArray(response)
                var item:JSONObject? = null
                val list = mutableListOf<Collector>()
                for (i in 0 until resp.length()) {
                    item = resp.getJSONObject(i)
                    val comments = item.getJSONArray("comments")
                    list.add(i, Collector(id = item.getInt("id"),
                                          name = item.getString("name"),
                                          telephone = item.getString("telephone"),
                                          email = item.getString("email"),
                                          comments = mutableListOf<Comment>()
                    ))
                }
                cont.resume(list)
            },
            {
                cont.resumeWithException(it)
            }))
    }
```
### Obtener un album
``` kotlin
    suspend fun getAlbum(albumId: Int) = suspendCoroutine<Album>{ cont ->

        requestQueue.add(getRequest("albums/$albumId",
            { response ->
                val resp = JSONObject(response)
                val album = Album(albumId = resp.getInt("id"),
                    name = resp.getString("name"), cover = resp.getString("cover"),
                    recordLabel = resp.getString("recordLabel"), releaseDate = resp.getString("releaseDate"), genre = resp.getString("genre"), description = resp.getString("description"), comments = getComments(resp.getJSONArray("comments")))
                cont.resume(album)
            },
            {
                cont.resumeWithException(it)
            }))
    }
```

### Obtener artistas

``` kotlin
suspend fun getArtist(artistId: Int) = suspendCoroutine<Artist> { cont ->

        requestQueue.add(getRequest("musicians/$artistId",
            { response ->
                val resp = JSONObject(response)
                val albumsJsonArray = resp.getJSONArray("albums")
                val albumList = mutableListOf<Album>()
                for (i in 0 until albumsJsonArray.length()) {
                    val albumJson = albumsJsonArray.getJSONObject(i)
                    val album = Album(
                        albumId = albumJson.getInt("id"),
                        name = albumJson.getString("name"),
                        cover = albumJson.getString("cover"),
                        releaseDate = albumJson.getString("releaseDate"),
                        description = albumJson.getString("description"),
                        genre = albumJson.getString("genre"),
                        recordLabel = albumJson.getString("recordLabel"),
                        comments = null
                    )
                    albumList.add(album)
                }
                val artist = Artist(
                    artistId = resp.getInt("id"),
                    name = resp.getString("name"),
                    image = resp.getString("image"),
                    description = resp.getString("description"),
                    birthDate = resp.getString("birthDate"),
                    albums = albumList
                )
                cont.resume(artist)
            },
            {
                cont.resumeWithException(it)
            })
        )
    }
```
### Obtener coleccionistas
``` kotlin
    suspend fun getCollector(collectorId: Int) = suspendCoroutine<Collector> { cont ->

        requestQueue.add(getRequest("collectors/$collectorId",
            { response ->
                val resp = JSONObject(response)
                val commentList = getComments(resp.getJSONArray("comments"))
                val collector = Collector(
                    id = resp.getInt("id"),
                    name = resp.getString("name"),
                    telephone = resp.getString("telephone"),
                    email = resp.getString("email"),
                    comments = commentList
                )
                cont.resume(collector)
            },
            {
                cont.resumeWithException(it)
            })
        )
    }
```
### Crear un album
```kotlin
    suspend fun postAlbum(body: JSONObject) = suspendCoroutine<Album>{ cont ->
        requestQueue.add(postRequest("albums", body,
            { albumJson ->
                val album = Album(
                    albumId = albumJson.getInt("id"),
                    name = albumJson.getString("name"),
                    cover = albumJson.getString("cover"),
                    releaseDate = albumJson.getString("releaseDate"),
                    description = albumJson.getString("description"),
                    genre = albumJson.getString("genre"),
                    recordLabel = albumJson.getString("recordLabel"),
                    comments = null
                )
                cont.resume(album)
            },
            {
                cont.resumeWithException(it)
            }))
    }
```
### Crear un comentario
```kotlin
    suspend fun postComment(body: JSONObject, idAlbum: Int) = suspendCoroutine<JSONObject>{ cont ->
        requestQueue.add(postRequest("albums/${idAlbum}/comments", body,
            { commentJson ->
                cont.resume(commentJson)
            },
            {
                cont.resumeWithException(it)
            }))
    }
```

## Implementación de Cache

Se realizaron dos estrategias de caché:

1. Se implemento una clase cache manager para consulta de información. Esta se encarga a traves de diferentes estructuras de datos HashMap de guardar la información consultada.

```kotlin
import android.content.Context
import com.mobiles.vinilosapp.models.Album
import com.mobiles.vinilosapp.models.Artist
import com.mobiles.vinilosapp.models.Collector
import com.mobiles.vinilosapp.models.Comment

class CacheManager(context: Context) {
    companion object{
        var instance: CacheManager? = null
        fun getInstance(context: Context) =
            instance ?: synchronized(this) {
                instance ?: CacheManager(context).also {
                    instance = it
                }
            }
    }
    private var detallesAlbum: HashMap<Int, Album> = hashMapOf()
    private var detalleArtist: HashMap<Int,Artist> = hashMapOf()
    private var collectorDetail: HashMap<Int,Collector> = hashMapOf()
    fun addAlbumDetail(albumId: Int, album: Album){
        if (!detallesAlbum.containsKey(albumId)){
            detallesAlbum[albumId] = album
        }
    }
    fun addCollectorDetail(collectorId: Int, collector: Collector){
        if (!collectorDetail.containsKey(collectorId)){
            collectorDetail[collectorId] = collector
        }
    }
    fun updateAlbumDetail(albumId: Int, album: Album){
        detallesAlbum[albumId] = album
    }
    fun addArtistDetail(artistId: Int, artist: Artist){
        if (!detalleArtist.containsKey(artistId)){
            detalleArtist[artistId] = artist
        }
    }

    fun getAlbumDetail(albumId: Int) : Album{
        return if (detallesAlbum.containsKey(albumId)) detallesAlbum[albumId]!! else Album(0, "cache", "cover", "01-01-2023","des", "genre", "record", ArrayList<Comment>() )
    }
    fun getCollectorDetail(collectorId: Int) : Collector{
        return if (collectorDetail.containsKey(collectorId)) collectorDetail[collectorId]!! else Collector(0, "name", "1234", "prueba@gmail.com", ArrayList<Comment>() )
    }
    fun getArtistDetail(artistId: Int) : Artist{
        return if (detalleArtist.containsKey(artistId)) detalleArtist[artistId]!! else Artist(0, "cache", "cover", "desc","01-01-2023",mutableListOf<Album>())
    }
    private var cacheObjects: HashMap<String, List<Any>> = hashMapOf()
    fun addListToCache(key: String, cacheObject: List<Any>){
        if (!cacheObjects.containsKey(key)){
            cacheObjects[key] = cacheObject
        }
    }

    fun updateListToCache(key: String, cacheObject: List<Any>){
        cacheObjects[key] = cacheObject
    }

    fun getListFromCache(key: String) : List<Any>{
        return if (cacheObjects.containsKey(key)) cacheObjects[key]!! else listOf<Any>()
    }

}
```

Para acceder a esta información se actualizó la logica en las consultas donde se evalua si existe o nó la información en caché antes de realizar la peticón a red, por ejemplo, para consultar albumes:

```kotlin
    private fun refreshDataFromNetwork() {
        try {
            viewModelScope.launch(Dispatchers.Default){
                withContext(Dispatchers.IO){
                    var potentialResp = CacheManager.getInstance(applicationViewModel.applicationContext).getListFromCache("Albums")
                    if (potentialResp.isEmpty()) {
                        Log.d("Cache decision", "return Albums from NetworkService")
                        var data = NetworkServiceAdapter.getInstance(getApplication()).getAlbums()
                        CacheManager.getInstance(applicationViewModel.applicationContext).addListToCache("Albums", data)
                        _albums.postValue(data)
                    } else {
                        Log.d("Cache decision", "return Albums from cache")
                        _albums.postValue(potentialResp as List<Album>?)
                    }

                }
                _eventNetworkError.postValue(false)
                _isNetworkErrorShown.postValue(false)
            }
        }
        catch (e:Exception){
            _eventNetworkError.value = true
        }
    }
```

2. Caché de imagenes: Se uso Glide con RequestOptions para evitar consultar siempre la imagen:

```kotlin
Glide.with(holder.itemView)
            .load(artist.image)
            .load(artist.image).apply(
                RequestOptions()
                    .placeholder(R.drawable.loading_animation)
                    .error(R.drawable.ic_broken_image))
            .into(holder.viewDataBinding.artistImage)
```




