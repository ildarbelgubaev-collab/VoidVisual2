# VoidVisual2
name: Build
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: {distribution: temurin, java-version: 21}
      - uses: gradle/actions/setup-gradle@v4
        with: {gradle-version: '9.2.1'}
      - run: |
          mkdir -p src/main/java/v src/main/resources
          echo "pluginManagement{repositories{maven{url='https://maven.fabricmc.net/'};gradlePluginPortal()}}rootProject.name='VoidVisual'">settings.gradle
          cat>build.gradle<<'E'
          plugins{id 'fabric-loom' version '1.14-SNAPSHOT';id 'java'}
          version='1.0.0';group='v';repositories{maven{url='https://maven.fabricmc.net/'}}
          dependencies{minecraft 'com.mojang:minecraft:1.21.11';mappings 'net.fabricmc:yarn:1.21.11+build.4:v2';modImplementation 'net.fabricmc:fabric-loader:0.18.4';modImplementation 'net.fabricmc.fabric-api:fabric-api:0.141.1+1.21.11'}
          java{sourceCompatibility=JavaVersion.VERSION_21;targetCompatibility=JavaVersion.VERSION_21}
          E
          echo '{"schemaVersion":1,"id":"voidvisual","version":"1.0.0","name":"VoidVisual","environment":"client","entrypoints":{"client":["v.C"]},"depends":{"fabricloader":">=0.18.4","minecraft":"~1.21.11","java":">=21","fabric-api":"*"}}'>src/main/resources/fabric.mod.json
          cat>src/main/java/v/C.java<<'E'
          package v;import net.fabricmc.api.*;import net.fabricmc.fabric.api.client.event.lifecycle.v1.*;
          import net.fabricmc.fabric.api.client.keybinding.v1.*;import net.fabricmc.fabric.api.client.rendering.v1.world.*;
          import net.minecraft.client.*;import net.minecraft.client.gui.*;import net.minecraft.client.gui.screen.*;
          import net.minecraft.client.gui.widget.*;import net.minecraft.client.option.*;import net.minecraft.client.render.*;
          import net.minecraft.client.util.*;import net.minecraft.client.util.math.*;import net.minecraft.entity.player.*;
          import net.minecraft.text.*;import net.minecraft.util.*;import net.minecraft.util.math.*;import org.lwjgl.glfw.*;
          public class C implements ClientModInitializer{static boolean jump=true,dia=true,gr=true;
          static float js=1.6f,jv=1f,ds=.35f,dv=2f,dh=.55f;static int jc=0xFF55FFFF,dc=0xFFFF55FF;
          static Vec3d pos;static long st;static int[] COL={0xFF55FFFF,0xFFFF55FF,0xFF55FF55,0xFFFFFF55,0xFFFF5555};
          public void onInitializeClient(){var cat=KeyBinding.Category.create(Identifier.of("voidvisual","main"));
          var key=KeyBindingHelper.registerKeyBinding(new KeyBinding("key.voidvisual",InputUtil.Type.KEYSYM,GLFW.GLFW_KEY_RIGHT_SHIFT,cat));
          ClientTickEvents.END_CLIENT_TICK.register(c->{while(key.wasPressed())c.setScreen(new S());
          if(c.player!=null){boolean g=c.player.isOnGround();if(jump&&gr&&!g&&c.player.getVelocity().y>.1){pos=c.player.getPos();st=System.currentTimeMillis();}gr=g;}});
          WorldRenderEvents.AFTER_ENTITIES.register(x->{var mc=MinecraftClient.getInstance();
          if(mc.world==null||x.consumers()==null)return;Vec3d cam=x.camera().getPos();MatrixStack m=x.matrices();
          VertexConsumer v=x.consumers().getBuffer(RenderLayer.getLines());
          if(jump&&pos!=null){float t=(System.currentTimeMillis()-st)/600f*jv;if(t<1){double r=js*t;
          for(int i=0;i<48;i++){double a=i*Math.PI/24,b=a+Math.PI/24;
          ln(v,m,pos.x+Math.cos(a)*r-cam.x,pos.y+.05-cam.y,pos.z+Math.sin(a)*r-cam.z,pos.x+Math.cos(b)*r-cam.x,pos.y+.05-cam.y,pos.z+Math.sin(b)*r-cam.z,jc);}}}
          if(dia){double an=System.currentTimeMillis()/1000.*dv;for(PlayerEntity p:mc.world.getPlayers()){
          if(p==mc.player&&mc.options.getPerspective().isFirstPerson())continue;
          Vec3d c=p.getPos().add(0,p.getHeight()+dh,0).subtract(cam),top=c.add(0,ds,0),bot=c.add(0,-ds,0);Vec3d[] s=new Vec3d[4];
          for(int i=0;i<4;i++){double a=an+i*Math.PI/2;s[i]=c.add(Math.cos(a)*ds*.6,0,Math.sin(a)*ds*.6);}
          for(int i=0;i<4;i++){ln(v,m,top,s[i],dc);ln(v,m,bot,s[i],dc);ln(v,m,s[i],s[(i+1)%4],dc);}}}});}
          static void ln(VertexConsumer v,MatrixStack m,Vec3d a,Vec3d b,int c){ln(v,m,a.x,a.y,a.z,b.x,b.y,b.z,c);}
          static void ln(VertexConsumer v,MatrixStack m,double a,double b,double c,double d,double e,double f,int col){
          var en=m.peek();v.vertex(en,(float)a,(float)b,(float)c).color(col).normal(en,0,1,0);
          v.vertex(en,(float)d,(float)e,(float)f).color(col).normal(en,0,1,0);}
          static class S extends Screen{S(){super(Text.literal("VoidVisual"));}
          protected void init(){int x=width/2-110,y=30;
          addDrawableChild(b(x,y,"Jump Circle: "+jump,()->jump=!jump));y+=24;
          addDrawableChild(sl(x,y,"Размер круга",js/3,v->js=(float)v*3));y+=24;
          addDrawableChild(sl(x,y,"Скорость круга",jv/3,v->jv=(float)v*3));y+=24;
          addDrawableChild(b(x,y,"Цвет круга",()->jc=nx(jc)));y+=30;
          addDrawableChild(b(x,y,"Head Diamond: "+dia,()->dia=!dia));y+=24;
          addDrawableChild(sl(x,y,"Размер ромба",ds,v->ds=(float)v));y+=24;
          addDrawableChild(sl(x,y,"Скорость ромба",dv/6,v->dv=(float)v*6));y+=24;
          addDrawableChild(sl(x,y,"Высота ромба",dh/1.5,v->dh=(float)v*1.5));y+=24;
          addDrawableChild(b(x,y,"Цвет ромба",()->dc=nx(dc)));}
          ButtonWidget b(int x,int y,String t,Runnable r){return ButtonWidget.builder(Text.literal(t),w->{r.run();clearAndInit();}).dimensions(x,y,220,20).build();}
          int nx(int c){for(int i=0;i<COL.length;i++)if(COL[i]==c)return COL[(i+1)%COL.length];return COL[0];}
          SliderWidget sl(int x,int y,String n,double val,java.util.function.DoubleConsumer set){
          return new SliderWidget(x,y,220,20,Text.literal(n),Math.max(0,Math.min(1,val))){
          protected void updateMessage(){setMessage(Text.literal(n+": "+Math.round(value*100)+"%"));}
          protected void applyValue(){set.accept(value);}};}
          public void render(DrawContext c,int a,int b,float d){super.render(c,a,b,d);
          c.drawCenteredTextWithShadow(textRenderer,"VOID VISUAL",width/2,12,0xFF55FFFF);}
          public boolean shouldPause(){return false;}}}
          E
      - run: |
          set +e;gradle build>/tmp/l 2>&1;code=$?;cat /tmp/l
          grep -m 20 "error:" /tmp/l|while IFS= read -r l;do echo "::error::$l";done;exit $code
      - run: |
          mkdir -p p/versions/VoidVisual;cp build/libs/VoidVisual-1.0.0.jar p/versions/VoidVisual/VoidVisual.jar
          echo '{"id":"VoidVisual","inheritsFrom":"1.21.11","type":"release","mainClass":"net.fabricmc.loader.impl.launch.knot.KnotClient","arguments":{"game":[],"jvm":["-DFabricMcEmu=net.minecraft.client.main.Main"]},"libraries":[{"name":"net.fabricmc:fabric-loader:0.18.4","url":"https://maven.fabricmc.net/"
