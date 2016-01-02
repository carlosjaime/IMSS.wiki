

<html>
  <head>
    <meta charset="utf-8">
   <title>IMSS</title>
   <meta name="viewport" content="width=device-width, user-scalable=no">
    <link rel="stylesheet" href="css/bootstrap.css" media="screen">

  <!--  <link rel="stylesheet" href="https://bootswatch.com/assets/css/custom.min.css">-->
  	    <!--<style type="text/css">
            #container{
               width:800px;
               margin:0 auto;
            }

  	    </style>-->
      <style media="screen">
      .row-fluid{width:100%;*zoom:1;}.row-fluid:before,.row-fluid:after{display:table;content:"";line-height:0;}
.row-fluid:after{clear:both;}
.row-fluid [class*="span"]{display:block;width:100%;min-height:30px;-webkit-box-sizing:border-box;-moz-box-sizing:border-box;box-sizing:border-box;float:left;margin-left:2.127659574468085%;*margin-left:2.074468085106383%;}
.row-fluid [class*="span"]:first-child{margin-left:0;}
.row-fluid .span12{width:100%;*width:99.94680851063829%;}
.row-fluid .span11{width:91.48936170212765%;*width:91.43617021276594%;}
.row-fluid .span10{width:82.97872340425532%;*width:82.92553191489361%;}
.row-fluid .span9{width:74.46808510638297%;*width:74.41489361702126%;}
.row-fluid .span8{width:65.95744680851064%;*width:65.90425531914893%;}
.row-fluid .span7{width:57.44680851063829%;*width:57.39361702127659%;}
.row-fluid .span6{width:48.93617021276595%;*width:48.88297872340425%;}
.row-fluid .span5{width:40.42553191489362%;*width:40.37234042553192%;}
.row-fluid .span4{width:31.914893617021278%;*width:31.861702127659576%;}
.row-fluid .span3{width:23.404255319148934%;*width:23.351063829787233%;}
.row-fluid .span2{width:14.893617021276595%;*width:14.840425531914894%;}
.row-fluid .span1{width:6.382978723404255%;*width:6.329787234042553%;}
.row-fluid .offset12{margin-left:104.25531914893617%;*margin-left:104.14893617021275%;}
.row-fluid .offset12:first-child{margin-left:102.12765957446808%;*margin-left:102.02127659574467%;}
.row-fluid .offset11{margin-left:95.74468085106382%;*margin-left:95.6382978723404%;}
.row-fluid .offset11:first-child{margin-left:93.61702127659574%;*margin-left:93.51063829787232%;}
.row-fluid .offset10{margin-left:87.23404255319149%;*margin-left:87.12765957446807%;}
.row-fluid .offset10:first-child{margin-left:85.1063829787234%;*margin-left:84.99999999999999%;}
.row-fluid .offset9{margin-left:78.72340425531914%;*margin-left:78.61702127659572%;}
.row-fluid .offset9:first-child{margin-left:76.59574468085106%;*margin-left:76.48936170212764%;}
.row-fluid .offset8{margin-left:70.2127659574468%;*margin-left:70.10638297872339%;}
.row-fluid .offset8:first-child{margin-left:68.08510638297872%;*margin-left:67.9787234042553%;}
.row-fluid .offset7{margin-left:61.70212765957446%;*margin-left:61.59574468085106%;}
.row-fluid .offset7:first-child{margin-left:59.574468085106375%;*margin-left:59.46808510638297%;}
.row-fluid .offset6{margin-left:53.191489361702125%;*margin-left:53.085106382978715%;}
.row-fluid .offset6:first-child{margin-left:51.063829787234035%;*margin-left:50.95744680851063%;}
.row-fluid .offset5{margin-left:44.68085106382979%;*margin-left:44.57446808510638%;}
.row-fluid .offset5:first-child{margin-left:42.5531914893617%;*margin-left:42.4468085106383%;}
.row-fluid .offset4{margin-left:36.170212765957444%;*margin-left:36.06382978723405%;}
.row-fluid .offset4:first-child{margin-left:34.04255319148936%;*margin-left:33.93617021276596%;}
.row-fluid .offset3{margin-left:27.659574468085104%;*margin-left:27.5531914893617%;}
.row-fluid .offset3:first-child{margin-left:25.53191489361702%;*margin-left:25.425531914893618%;}
.row-fluid .offset2{margin-left:19.148936170212764%;*margin-left:19.04255319148936%;}
.row-fluid .offset2:first-child{margin-left:17.02127659574468%;*margin-left:16.914893617021278%;}
.row-fluid .offset1{margin-left:10.638297872340425%;*margin-left:10.53191489361702%;}
.row-fluid .offset1:first-child{margin-left:8.51063829787234%;*margin-left:8.404255319148938%;}
[class*="span"].hide,.row-fluid [clSeccion 1ass*="span"].hide{display:none;}
[class*="span"].pull-right,.row-fluid [class*="span"].pull-right{float:right;}
.input-block-level{display:block;width:100%;min-height:30px;-webkit-box-sizing:border-box;-moz-box-sizing:border-box;box-sizing:border-box;}

      #result{
        font-size: 18px;
        font-weight: bold;
      }
      #result2{
        font-size: 18px;
        font-weight: bold;
      }
      #result3{
        font-size: 18px;
        font-weight: bold;
      }

        </style>
        <script src="js/jquery.min.js" type="text/javascript"></script>


        <script type="text/javascript">
            $(document).ready(function(){
//BUSCAR NNI
                $("#result").css('display','none');
                $(".jumbotron").css('display','none');
                 function buscar(){

                      var title=$("#search").val();

                      if(title!=""){
                        $("#result").fadeIn("fast");
                        $(".jumbotron").fadeIn("fast");
                        $("#result").text("Buscando....");
                         $.ajax({
                            type:"post",
                            url:"buscar.php",
                            data:"busc_nni="+title,
                            success:function(data){
                                $("#result").html(data);
                                $("#search").val("");
                             }
                          });
                      }



                 }

                  $("#button").click(function(){
                  	 buscar();
                  });

                  $('#search').keyup(function(e) {
                     if(e.keyCode == 13) {
                        buscar();
                      }
                  });

        //BUSCAR AREA

        function buscar2(){

             var title=$("#busarea").val();

             if(title!=""){
               $("#result2").fadeIn("fast");
               $(".jumbotron").fadeIn("fast");
               $("#result2").text("Buscando....");
                $.ajax({
                   type:"post",
                   url:"buscar.php",
                   data:"busc_area="+title,
                   success:function(data){
                       $("#result2").html(data);
                    }
                 });
             }



        }

         $("#button2").click(function(){
            buscar2();
         });




        //BUSCAR CLINICA

        function buscar3(){

             var title=$("#busclinica").val();

             if(title!=""){
               $("#result3").fadeIn("fast");
               $(".jumbotron").fadeIn("fast");
               $("#result3").text("Buscando....");
                $.ajax({
                   type:"post",
                   url:"buscar.php",
                   data:"busc_clinica="+title,
                   success:function(data){
                       $("#result3").html(data);
                    }
                 });
             }



        }

         $("#button3").click(function(){
            buscar3();
         });





            });


        </script>
        <script language="javascript">
$(document).ready(function() {

  $("#ocultar-res").click(function(){

    $("#result").hide();
$(".jumbotron").hide();
  });

    $().ajaxStart(function() {
           $("#enviardatos").attr("submit","disabled", true);
//$('#loadingdatos').show();
  //      $('#mensajeregdatos').hide();
    }).ajaxStop(function() {
//$('#loadingdatos').show();
        //$('#mensajeregdatos').fadeIn('slow');
    });
    $('#form, #fat, #registrardep').submit(function() {
        $.ajax({
            type: 'POST',
            url: $(this).attr('action'),
            data: $(this).serialize(),
            success: function(data) {
                  $("#enviardatos").attr("submit","disabled", false);
                  $('#alerta').fadeIn("fast");
                $('#resultenvio').html(data).fadeIn("fast");
                $( '#registrardep' ).reset();
                 $('#myModal').hide('hide');
            }
        })

        return false;
    });
});
</script>

<script type='text/javascript'>

function validateForm() {
    var x = document.forms["registrardep"]["nni"].value;
    if (x == null || x == "") {
        alert("Ingresa el NNI");
        return false;
    }
}

</script>
  </head>

    <nav class="navbar navbar-default">
  <div class="container-fluid">
    <div class="navbar-header">
  <img src="logoimss.png" width="60px" height="70px"/><br/>

      <button type="button" class="navbar-toggle collapsed" data-toggle="collapse" data-target="#bs-example-navbar-collapse-2">
        <span class="sr-only">Toggle navigation</span>
        <span class="icon-bar"></span>
        <span class="icon-bar"></span>
        <span class="icon-bar"></span>
      </button>

    <a class="navbar-brand" href="#">INSTITUTO MEXICANO DEL SEGURO SOCIAL</a>
  </div>


    <div class="collapse navbar-collapse" id="bs-example-navbar-collapse-2">


      <ul class="nav navbar-nav navbar-right">
        <li><a href="#" data-toggle="modal" data-target="#myModal"><button class="btn btn-primary" id="ocultar-res">CAPTURAR NUEVO EQUIPO</button></a></li>
      </ul>
    </div>
  </div>
</nav>
<body>
        <div id="container">

          <ul class="nav nav-tabs">
            <!--<li class="active"><a href="#sec1" data-toggle="tab" aria-expanded="true">NNI</a></li>
            <li class=""><a href="#sec2" data-toggle="tab" aria-expanded="false" >Area</a></li>
            <li class=""><a href="#sec3" data-toggle="tab" aria-expanded="false">Clinica</a></li>
-->

            <li class="dropdown">
              <a class="dropdown-toggle" data-toggle="dropdown" href="#">
              BUSCAR POR:<span class="caret"></span>
              </a>
              <ul class="dropdown-menu">
                <li><a href="#sec1" data-toggle="tab">NNI</a></li>
                <li class="divider"></li>
                <li><a href="#sec2" data-toggle="tab">Area</a></li>
                <li class="divider"></li>
                <li><a href="#sec3" data-toggle="tab">Clinica</a></li>
              </ul>
            </li>
          </ul>
          <div id="myTabContent" class="tab-content">
            <div class="tab-pane fade active in" id="sec1">
                <h2 align="center" class="text-danger">NNI</h2>
              <p>
                <input type="tel" id="search"  class="form-control input-lg" placeholder="Ingrese el NNI"/>
                <br/>
                <input type="button" class="btn btn-info" id="button" value="BUSCAR" />
                <div class="jumbotron">
                  <p>
    <div id="result"></div>
    </p>
   </div>
              </p>
            </div>
            <div class="tab-pane fade" id="sec2">
              <h2 align="center" class="text-danger">Area</h2>
<p>
  <select class="form-control" name="busc_area" id="busarea">
    

    <option value="Oftamologia">Oftamologia</option>
   
    <option value="Informatica">Informatica</option>
   
    <option value="Pediatria">Pediatria</option>
   
    <option value="Conservacion">Conservacion</option>
   
    <option value="Urgencias">Urgencias</option>
     </select>
  <br/>
  <input type="button" class="btn btn-info" id="button2" value="BUSCAR" />
</p>
<div class="jumbotron">
  <p>
<div id="result2"></div>
</p>
</div>

            </div>
            <div class="tab-pane fade" id="sec3">
              <h2 align="center" class="text-danger">Clinica</h2>
              <p>
                <select class="form-control" name="busc_clinica" id="busclinica">
                  

                  <option value="Tula">Tula</option>
                 
                  <option value="Tepeji">Tepeji</option>
                 
                  <option value="Pachuca">Pachuca</option>
                 
                  <option value="Actopan">Actopan</option>
                 
                  <option value="Mixquiahuala">Mixquiahuala</option>
                                 </select>
                <br/>
                <input type="button" class="btn btn-info" id="button3" value="BUSCAR" />
              </p>
              <div class="jumbotron">
                <p>
              <div id="result3"></div>
              </p>
              </div>

              </div>

            <div class="tab-pane fade" id="dropdown1">
              <p>Etsy mixtape wayfarers, ethical wes anderson tofu before they sold out mcsweeney's organic lomo retro fanny pack lo-fi farm-to-table readymade. Messenger bag gentrify pitchfork tattooed craft beer, iphone skateboard locavore carles etsy salvia banksy hoodie helvetica. DIY synth PBR banksy irony. Leggings gentrify squid 8-bit cred pitchfork.</p>
            </div>
            <div class="tab-pane fade" id="dropdown2">
              <p>Trust fund seitan letterpress, keytar raw denim keffiyeh etsy art party before they sold out master cleanse gluten-free squid scenester freegan cosby sweater. Fanny pack portland seitan DIY, art party locavore wolf cliche high life echo park Austin. Cred vinyl keffiyeh DIY salvia PBR, banh mi before they sold out farm-to-table VHS viral locavore cosby sweater.</p>
            </div>
          </div>


        </div>

        <!-- Modal -->
        <div class="modal fade myModal" id="myModal" tabindex="-1" role="dialog" aria-labelledby="myModal" aria-hidden="true">
          <div class="modal-dialog">
            <div class="modal-content">
              <div class="modal-header">
                <button type="button" class="close" data-dismiss="modal" aria-hidden="true">x</button>
                <h4 class="modal-title">Capturar Nuevo Equipo</h4>
              </div>
              <div class="modal-body">
              <p>
                <div class="row-fluid">
           <form class="form well" name="registrardep" id="registrardep" method="post" onsubmit="return validateForm()" action="registrodepa.php">
               <div class="row-fluid">
                   <div class="control-group span4">
                       <label for="first-name">NNI</label>
                       <input  name="nni" id="nni" type="tel" class="input-block-level">
                   </div>
                   <div class="control-group span4">
                       <label for="last-name">Serie</label>
                       <input  name="serie" id="serie" type="text" class="input-block-level">
                   </div>
                   <div class="control-group span4">
                       <label for="last-name">Equipo</label>
                       <input  name="equipo" id="equipo" type="text" class="input-block-level">
                   </div>

                   <div class="control-group span4">

                     <label for="select" class="col-lg-2 control-label">Areas</label>
       <div class="col-lg-10">
         <select class="form-control" name="area" id="area">
           

           <option value="Oftamologia">Oftamologia</option>
          
           <option value="Informatica">Informatica</option>
          
           <option value="Pediatria">Pediatria</option>
          
           <option value="Conservacion">Conservacion</option>
          
           <option value="Urgencias">Urgencias</option>
                   </select>

                      </div>

                 </div>


                 <div class="control-group span4">
                   <label for="select" class="col-lg-2 control-label">Clinicas</label>
     <div class="col-lg-10">
       <select class="form-control" name="clinica" id="clinica">
         

         <option value="Tula">Tula</option>
        
         <option value="Tepeji">Tepeji</option>
        
         <option value="Pachuca">Pachuca</option>
        
         <option value="Actopan">Actopan</option>
        
         <option value="Mixquiahuala">Mixquiahuala</option>
               </select>

                    </div>

               </div>
               </div>
               <div class="row-fluid">
                 <label class="control-label">Costos</label>
  <div class="input-group">
    <span class="input-group-addon">$</span>
    <input type="text"  name="costos" id="costos" class="form-control">

                 </div>




       </div>
     </fieldset>


              </p>
              </div>

              <div class="modal-footer">
                <div class="alert alert-success" id="alerta" style="display:none;"><div id="resultenvio" style="display:none;"></div></div>
                <button type="button" class="btn btn-default" data-dismiss="modal">Cancelar</button>
                <button type="submit" id="enviardatos" class="btn btn-primary">Guardar</button>
                   </form>
              </div>
            </div>
          </div>
        </div>

</div>

        <script src="js/bootstrap.min.js"></script>
   <script src="js/custom.js"></script>
  </body>
</html>
