
  public function login(){
        $data=I('get.');
        $rule=array(
            'user_account'=>array(null,null,true),
            'user_name'=>array(null,null,true),
            'id'=>array('egNum',null,true),
        );
        $this->verify($rule,$data);
        foreach($rule as $k=>$v){
            isset($data[$k])?$save[$k]=$data[$k]:'';
        }
        var_dump($save);die();

    } 