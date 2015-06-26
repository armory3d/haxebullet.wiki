Download Bullet Physics 2.82 (you can use the newest version but may have to change some code in the Haxe Bindings if the API has changed. I didn't try it).

http://bulletphysics.org/wordpress/

You can use premake from the console to build a Visual Studio Solution. Just look around in the Bullet Sources, there are instructions, it's easy.

When the Bullet.sln is created, just open it and compile to static libs. It should do everything needed by itself.

(if you use a linux distro you can make a Code::Blocks Project).

You will get

BulletCollision.lib
BulletDynamics.lib
BulletSoftBody.lib (there are no bindings yet, but you can try to extend)
LinearMath.lib

Put your buildXML metadata in the Bullet.hx file right after the typedef BtScalar = Float.

`@:buildXml("<files id='haxe'><compilerflag value='-IC:/path/to/headerfiles'/></files><target id='haxe'><lib name='C:/LinearMath.lib'/><lib name='C:/BulletCollision.lib'/><lib name='C:/BulletDynamics.lib'/></target>")`

You just need the header-files (*.h).

It's easy to extend I think if you miss something from the library.

And you should update hxcpp and haxe first, if needed.

That's the way I did it, and I am an cpp noob, so I don't know if it's the best way hehe.