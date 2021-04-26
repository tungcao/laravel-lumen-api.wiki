<!-- wp:image {"id":31,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="https://mrtungcao.files.wordpress.com/2021/04/screen-shot-2021-04-26-at-11.54.08.png?w=1024" alt="" class="wp-image-31"/><figcaption>The stunningly fast micro-framework by Laravel.</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>I recently developed an API with Laravel for a mini-project. I decided to build API with Lumen, since it’s a far lighter and faster framework than Laravel.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Lumen is a micro-framework built on top of Laravel’s core components. Lumen utilizes a lot of familiar concepts from Laravel such as Eloquent, caching, routing, middleware and it’s service container.<br>One major advantage of Lumen is it’s speed, as a result the framework is designed for building fast micro-services or APIs.<br>Though this tutorial is about Lumen, a simple understanding of how Laravel works is all you need to follow along.</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2><strong>Prepare</strong></h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>We need local server environment (PHP and MySQL). I using MAMP (free)</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Create new database with name: <code>laravel_lumen1</code></p>
<!-- /wp:paragraph -->

<!-- wp:columns -->
<div class="wp-block-columns"><!-- wp:column {"width":"100%"} -->
<div class="wp-block-column" style="flex-basis:100%"><!-- wp:image -->
<figure class="wp-block-image"><img src="blob:https://mrtungcao.wordpress.com/bcfdf167-9790-4cff-b9ab-31b0d3619dc9" alt=""/><figcaption>MAMP free</figcaption></figure>
<!-- /wp:image --></div>
<!-- /wp:column --></div>
<!-- /wp:columns -->

<!-- wp:quote -->
<blockquote class="wp-block-quote"><p>MAMP is a free, local server environment that can be installed under macOS and Windows with just a few clicks.</p><cite><a href="https://www.mamp.info/">https://www.mamp.info/</a></cite></blockquote>
<!-- /wp:quote -->

<!-- wp:heading -->
<h2><strong>Setting up Lumen</strong></h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Lumen utilizes&nbsp;<a href="http://getcomposer.org/">Composer</a>&nbsp;to manage its dependencies. So, before using Lumen, make sure you have Composer installed on your machine.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Install Lumen by issuing the Composer&nbsp;<code>create-project</code>&nbsp;command in your terminal:</p>
<!-- /wp:paragraph -->

<!-- wp:syntaxhighlighter/code -->
<pre class="wp-block-syntaxhighlighter-code">composer create-project --prefer-dist laravel/lumen blog</pre>
<!-- /wp:syntaxhighlighter/code -->

<!-- wp:paragraph -->
<p>All of the configuration options for the Lumen framework are stored in the <code>.env</code> file. Once Lumen is installed, you should also <a href="https://lumen.laravel.com/docs/8.x/configuration#environment-configuration">configure your local environment</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p></p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2 id="46e7"><strong>What we'll be building</strong></h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p id="0090">We’ll be building a simple REST API that handles Create, Read, Update and Delete tasks for a <code>product resource</code> . Our <code>endpoints</code></p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul><li>GET /products — Fetch all product resource</li><li>GET /product/{id} — Fetch a product resource by id</li><li>POST /product— Create a new product resource</li><li>PUT /product/{id} — Update a product resource by id</li><li>DELETE /product/{id} — Delete a product resource by id</li></ul>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p></p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2 id="f55b">Database and Migrations</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p id="f55b">Let’s create our migration file. Run the following command:</p>
<!-- /wp:paragraph -->

<!-- wp:syntaxhighlighter/code -->
<pre class="wp-block-syntaxhighlighter-code">php artisan make:migration create_products_table</pre>
<!-- /wp:syntaxhighlighter/code -->

<!-- wp:paragraph -->
<p id="f55b">This will create a new migration file for you in the <code>database/migrations</code> directory. Our<code> product resource </code>will have the following attributes, <code>name</code>, <code>price</code> and <code>description</code>.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p id="e04a">Add the following code to the newly created migration file.</p>
<!-- /wp:paragraph -->

<!-- wp:syntaxhighlighter/code {"language":"php","align":"center"} -->
<pre class="wp-block-syntaxhighlighter-code aligncenter">&lt;?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateProductsTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('products', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->integer('price');
            $table->longText('description');     
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('products');
    }
}
</pre>
<!-- /wp:syntaxhighlighter/code -->

<!-- wp:paragraph -->
<p>Edit <code>.env</code> with your <code>database</code> configurations</p>
<!-- /wp:paragraph -->

<!-- wp:syntaxhighlighter/code -->
<pre class="wp-block-syntaxhighlighter-code">APP_NAME=Lumen
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost:8888/laravel/lument1
APP_TIMEZONE=UTC

LOG_CHANNEL=stack
LOG_SLACK_WEBHOOK_URL=

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=8889
DB_DATABASE=laravel_lumen1
DB_USERNAME=root
DB_PASSWORD=root

CACHE_DRIVER=file
QUEUE_CONNECTION=sync
</pre>
<!-- /wp:syntaxhighlighter/code -->

<!-- wp:paragraph -->
<p>And then run the following command to execute the migration.</p>
<!-- /wp:paragraph -->

<!-- wp:syntaxhighlighter/code -->
<pre class="wp-block-syntaxhighlighter-code">php artisan migrate</pre>
<!-- /wp:syntaxhighlighter/code -->

<!-- wp:heading -->
<h2 id="bc5c"><strong>Creating our Product Model </strong></h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p id="1dbf">Navigate to the <code>app\Models</code> directory and create a new <code>model</code> called <code>Product.php</code></p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":50,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="https://mrtungcao.files.wordpress.com/2021/04/screen-shot-2021-04-26-at-13.53.23.png?w=440" alt="" class="wp-image-50"/><figcaption>app\Models\Product.php</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p id="151d">Unlike Laravel, Lumen does not initially load Eloquent and Facades. To be able to use them, we have to uncomment the following lines of code located in <code>app\bootstrap\app.php</code></p>
<!-- /wp:paragraph -->

<!-- wp:syntaxhighlighter/code -->
<pre class="wp-block-syntaxhighlighter-code">// from comment
// $app->withFacades();
// $app->withEloquent();

// to uncomment
$app->withFacades();
$app->withEloquent();</pre>
<!-- /wp:syntaxhighlighter/code -->

<!-- wp:heading -->
<h2 id="7071"><strong>Controller Methods</strong></h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p id="44aa">Let’s create our <code>controller</code>. Navigate to the <code>app\Http\Controller</code> directory and create a <code>ProductController.php</code> file. Add the following code to the <code>controller</code> you just created.</p>
<!-- /wp:paragraph -->

<!-- wp:syntaxhighlighter/code {"language":"php"} -->
<pre class="wp-block-syntaxhighlighter-code">&lt;?php

namespace App\Http\Controllers;

use App\Models\Product;
use Illuminate\Http\Request;


class ProductController extends Controller
{
    /**
     * Create a new controller instance.
     *
     * @return void
     */
    public function index()
    {

        $products = Product::all();

        return response()->json($products);
    }

    public function create(Request $request)
    {
        $product = new Product;

        $product->name = $request->name;
        $product->price = $request->price;
        $product->description = $request->description;

        $product->save();

        return response()->json($product);
    }

    public function show($id)
    {
        $product = Product::find($id);

        return response()->json($product);
    }

    public function update(Request $request, $id)
    {
        $product = Product::find($id);

        $product->name = $request->input('name');
        $product->price = $request->input('price');
        $product->description = $request->input('description');
        $product->save();
        return response()->json($product);
    }

    public function destroy($id)
    {
        $product = Product::find($id);
        $product->delete();

        return response()->json('product removed successfully');
    }
}</pre>
<!-- /wp:syntaxhighlighter/code -->

<!-- wp:list -->
<ul><li><code>index</code>&nbsp;method returns all available products as a&nbsp;<code>JSON</code>&nbsp;response.</li><li><code>create</code>&nbsp;method creates a new&nbsp;<code>product</code>&nbsp;and returns the newly created&nbsp;<code>product</code>&nbsp;as a&nbsp;<code>JSON</code>&nbsp;response.</li><li><code>show</code>&nbsp;method returns a single product resource by its&nbsp;<code>id</code>. This is also returned as a&nbsp;<code>JSON</code>&nbsp;response.</li><li><code>update</code>&nbsp;method updates a single product resource by its&nbsp;<code>id</code>&nbsp;as well.</li><li><code>delete</code>&nbsp;method deletes a product resource by its&nbsp;<code>id</code>&nbsp;and returns a&nbsp;<code>success</code>&nbsp;message.</li></ul>
<!-- /wp:list -->

<!-- wp:heading -->
<h2 id="ae04"><strong>Routes</strong></h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p id="6d12">It’s time to finally add our <code>routes</code>. Open up the <code>routes\web.php</code> file in the <code>routes</code> folder and add the following code:</p>
<!-- /wp:paragraph -->

<!-- wp:syntaxhighlighter/code {"language":"php"} -->
<pre class="wp-block-syntaxhighlighter-code">&lt;?php

/** @var \Laravel\Lumen\Routing\Router $router */

/*
|--------------------------------------------------------------------------
| Application Routes
|--------------------------------------------------------------------------
|
| Here is where you can register all of the routes for an application.
| It is a breeze. Simply tell Lumen the URIs it should respond to
| and give it the Closure to call when that URI is requested.
|
*/

// $router->get('/', function () use ($router) {
//     return $router->app->version();
// });

$router->group(['prefix' => 'api/v1'], function () use ($router) {
    $router->get('/products', 'ProductController@index');
    $router->post('/product', 'ProductController@create');
    $router->get('/product/{id}', 'ProductController@show');
    $router->put('/product/{id}', 'ProductController@update');
    $router->delete('/product/{id}', 'ProductController@destroy');
});</pre>
<!-- /wp:syntaxhighlighter/code -->

<!-- wp:heading -->
<h2 id="120b"><strong>Seeding our Database</strong></h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p id="7133">Before we start testing our <code>endpoints</code>, let’s create some sample data to work with.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Create file <code>ProductFactory.php</code> in <code>database\factories\</code> with following code:</p>
<!-- /wp:paragraph -->

<!-- wp:syntaxhighlighter/code {"language":"php"} -->
<pre class="wp-block-syntaxhighlighter-code">&lt;?php

namespace Database\Factories;

use App\Models\Product;
use Illuminate\Database\Eloquent\Factories\Factory;

class ProductFactory extends Factory
{
    /**
     * The name of the factory's corresponding model.
     *
     * @var string
     */
    protected $model = Product::class;

    /**
     * Define the model's default state.
     *
     * @return array
     */
    public function definition()
    {
        return [
            'name' => $this->faker->name,
            'price' => rand(10000, 300000),
            'description'=>$this->faker->text,
        ];
    }
}</pre>
<!-- /wp:syntaxhighlighter/code -->

<!-- wp:paragraph -->
<p id="7133">Let’s start by creating our <code>seed</code>. Run:<br><br><code>php artisan make:seed ProductsTableSeeder</code><br><br>This will create a <code>ProductsTableSeeder.php</code> file in the <code>database/seeders</code> directory. Edit the file with the following code:</p>
<!-- /wp:paragraph -->

<!-- wp:syntaxhighlighter/code {"language":"php"} -->
<pre class="wp-block-syntaxhighlighter-code">&lt;?php

namespace Database\Seeders;
use Illuminate\Database\Seeder;

use App\Models\Product;

class ProductsTableSeeder extends Seeder
{
    /**
     * Run the database seeds.
     *
     * @return void
     */
    public function run()
    {
        // we will insert 30 sample product
        Product::factory()->count(30)->create(); 
    }
}</pre>
<!-- /wp:syntaxhighlighter/code -->

<!-- wp:paragraph -->
<p>Next, edit the <code>DatabaseSeeder.php</code> file in the <code>database\seeds</code> directory with the following code:</p>
<!-- /wp:paragraph -->

<!-- wp:syntaxhighlighter/code {"language":"php"} -->
<pre class="wp-block-syntaxhighlighter-code">&lt;?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use Database\Seeders\ProductsTableSeeder;

class DatabaseSeeder extends Seeder
{
    /**
     * Run the database seeds.
     *
     * @return void
     */
    public function run()
    {
        $this->call(ProductsTableSeeder::class);
    }
}</pre>
<!-- /wp:syntaxhighlighter/code -->

<!-- wp:paragraph -->
<p>Next, run seeders with command:</p>
<!-- /wp:paragraph -->

<!-- wp:syntaxhighlighter/code -->
<pre class="wp-block-syntaxhighlighter-code">php artisan db:seed</pre>
<!-- /wp:syntaxhighlighter/code -->

<!-- wp:paragraph -->
<p>You well received result like bellow.</p>
<!-- /wp:paragraph -->

<!-- wp:syntaxhighlighter/code -->
<pre class="wp-block-syntaxhighlighter-code">Seeding: Database\Seeders\ProductsTableSeeder
Seeded:  Database\Seeders\ProductsTableSeeder (63.50ms)
Database seeding completed successfully.</pre>
<!-- /wp:syntaxhighlighter/code -->

<!-- wp:paragraph -->
<p>You can view the inserted data in your localhost <a href="http://localhost:8888/phpmyadmin">http://localhost:8888/phpmyadmin</a></p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2 id="b966"><strong>Testing our API</strong></h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p id="4511">We’ll be making use of <a href="https://www.getpostman.com/postman">Postman</a> to test our API. You can read more on getting started with Postman <a href="https://www.getpostman.com/docs/postman/launching_postman/installation_and_updates">here</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2 id="64a4"><strong>Conclusion</strong></h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p id="48dd">In this tutorial, we’ve learnt how to build a simple <code>REST</code> API with Lumen. Since the API isn’t production ready, there are a lot of improvements that can be made. You can find the repo on Github <a href="https://github.com/tungcao/laravel-lumen-api/" target="_blank" rel="noreferrer noopener">here</a> and make contributions.</p>
<!-- /wp:paragraph -->