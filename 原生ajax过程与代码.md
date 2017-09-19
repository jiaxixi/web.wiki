function ajax(url,fnSucc.fnFaild){
//参数：1.连接服务器的地址；2.成功是函数；3.失败时函数
//1.创建XMLHttpRequest对象
   var oAjax = null;
   if(window.XMLHttpRequest){
       oAjax = new XMLHtttpRequest();//ie6及以下不兼容
   }else{
       oAjax = new ActiveObject("microsoft.XMLHTTP")
   }
//2.规定请求类型
  oAjax.open('GET',url,true);//true表示异步，false表示同步
//3.发送请求
 oAjax.send();//GET方法send可以不填参数或写null，post方法要写参数，否则没意义
//4.接受服务器的返回，onreadystatechange时间会在每一次readyState变化时触发（有些浏览器也可能不会触发），所以我们要关心最后一次
  oAjax.onreadystatechange = function(){
     if(oAjax.readystate===4){//成功
          if(oAjax.status===200){
              //alert('成功:'+oAjax.responseText);
              fnSucc(oAjax.responseText);
          }else{
              //alert('失败');
              if(fnFaild){
                  fnFaild();
              }
          }
      }
  }
}