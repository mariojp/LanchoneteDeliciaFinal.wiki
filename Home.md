Welcome to the LanchoneteDeliciaFinal wiki!

Outro Adapter:

package ws.domore.lanchonetedelicia;

import android.content.Context;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.ArrayAdapter;
import android.widget.BaseAdapter;
import android.widget.TextView;

import java.util.List;

import static android.view.View.inflate;

public class AdapterProduto extends BaseAdapter {

    private List<Produto> produtos;
    private Context context;

    public AdapterProduto(List<Produto> lista, Context context){
        this.produtos = lista;
        this.context = context;
    }

    @Override
    public int getCount() {
        return produtos.size();
    }

    @Override
    public Produto getItem(int i) {
        return produtos.get(i);
    }

    @Override
    public long getItemId(int i) {
        return produtos.get(i).get_id();
    }

    @Override
    public View getView(int i, View view, ViewGroup viewGroup) {
        LayoutInflater inflater = (LayoutInflater) context.getSystemService(Context.LAYOUT_INFLATER_SERVICE);
        View v;
        if(view == null){
            v =  inflater.inflate(R.layout.list_item_produto, viewGroup,false);
        }else{
            v = view;
        }
        TextView tvnome = v.findViewById(R.id.text_view_nome);
        TextView tvdesc = v.findViewById(R.id.text_view_descricao);
        Produto p = getItem(i);
        tvnome.setText(p.getNome());
        tvdesc.setText(p.getDescricao());
        return v;
    }


}

