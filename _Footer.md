![清风](http://b334.photo.store.qq.com/psb?/V10X0e122z1LoK/lDFABDF50IRFs7LRZdgrJYVFO8uXOHWdpel9h0c0AQ0!/b/dPE4IsdWAgAA&bo=XwOAAl8DgAIBCC8!&rf=viewer_4)
![清风](http://b334.photo.store.qq.com/psb?/V10X0e122z1LoK/lDFABDF50IRFs7LRZdgrJYVFO8uXOHWdpel9h0c0AQ0!/b/dPE4IsdWAgAA&bo=XwOAAl8DgAIBCC8!&rf=viewer_4)
![清风](http://b334.photo.store.qq.com/psb?/V10X0e122z1LoK/lDFABDF50IRFs7LRZdgrJYVFO8uXOHWdpel9h0c0AQ0!/b/dPE4IsdWAgAA&bo=XwOAAl8DgAIBCC8!&rf=viewer_4)

public function index()
    {
        if($_GET['action'] == 'export') $this->_end_message = '导出售后服务申请';
        $this->finder('aftersales_mdl_return_product',array(
            'title'=>app::get('aftersales')->_('售后服务管理'),
            'actions'=>array(
                        ),'use_buildin_set_tag'=>true,'use_buildin_recycle'=>true,'use_buildin_filter'=>true,
            ));
    }