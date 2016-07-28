取代Grid组件。更React风格化。给开发者更多控制，更多灵活。

## 一个简单的demo

```
list: [{
                id: 3,
                name: '小明',
                age: '10'
            }, {
                id: 4,
                name: '小红',
                age: '15',
                _gm_select: true
            }],
```

一共5个组件:
- `Sheet` 表格组件。list对应表格数据，格式[Object,Object]。loading显示loading状态。
- `SheetColumn` 声明表格的列信息，需要多个配合，顺序体现到表格从左右到。field对应数据的字段。name对应表头名。children为函数，参数是某条数据该列的值和索引，告诉组件如何渲染。
- `SheetAction` 声明表格的操作信息。children为函数，参数是某条数据和索引，提供按钮渲染数据或操作按钮点击需要的信息。
- `SheetSelect` 声明表格的选择信息，有单选onSelect。有全选onSelectAll。
- `SheetBatchAction` 声明表格的批量操作信息。children就没有必要时函数了，因为批量操作需要的信息调用方都有。

另外可以配合`Pagination``PaginationText`使用，使用情况无差别，只需放在`Sheet`内即可。

`Sheet`需包裹其他组件，其他组件在`Sheet`中无顺序要求，`Sheet`会自动安排各项组件的位置。

```javascript
import {Sheet, Pagination, PaginationText} from 'Sheet';

const {SheetColumn, SheetAction, SheetSelect, SheetBatchAction} = Sheet;

var SheetWrap = React.createClass({
    getInitialState(){
        return {
            list: [{
                id: 3,
                name: '偶们啊啊发骚发所发生的',
                age: '10'
            }, {
                id: 4,
                name: 'haha',
                age: '15',
                _gm_select: true
            }],
            pagination: {
                count: 80,
                offset: 10,
                limit: 10
            },
            loading: true
        };
    },
    render(){
        return (
            <Sheet list={this.state.list} loading={this.state.loading}>
                <SheetColumn field="id" name="id">
                    {(value, i) => (value + i)}
                </SheetColumn>
                <SheetColumn field="name" name="name" style={{width: '150px'}}></SheetColumn>
                <Pagination data={this.state.pagination} toPage={this.handlePage}></Pagination>
                <PaginationText data={this.state.pagination}></PaginationText>
                <SheetAction>
                    {(value, i) => (
                        <div>
                            <button className="btn btn-xs btn-default gm-marginRight5"
                                    onClick={this.handleAction.bind(this, value, i)}>删除
                            </button>
                            < SplitButton bsSize="xsmall" title={'下拉框'} id="asdfas">
                                <MenuItem eventKey="1">Action</MenuItem>
                                <MenuItem eventKey="2">Another action</MenuItem>
                            </SplitButton>
                        </div>
                    )}
                </SheetAction>
                <SheetSelect onSelect={this.handleSelect} onSelectAll={this.handleSelectAll}></SheetSelect>
                <SheetBatchAction>
                    <button className="btn btn-primary btn-sm gm-marginRight5" onClick={this.handleBatchAction}>批量操作
                    </button>
                    <button className="btn btn-default btn-sm" onClick={this.handleBatchAction}>批量操作2</button>
                </SheetBatchAction>
            </Sheet>
        );
    },
    componentDidMount(){
        setTimeout(() => {
            this.setState({
                loading: false
            });
        }, 1000);
    },
    handlePage(){
        console.log(arguments);
    },
    handleAction(value, i){
        console.log(value, i);
    },
    handleBatchAction(){
        console.log(_.filter(this.state.list, value => value._gm_select));
    },
    handleSelect(checked, i){
        const list = this.state.list;
        list[i]._gm_select = checked;
        this.setState({
            list
        });
    },
    handleSelectAll(checked){
        this.setState({
            list: _.map(this.state.list, value => {
                value._gm_select = checked;
                return value;
            })
        });
    }
});
```