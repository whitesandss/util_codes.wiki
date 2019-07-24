Welcome to the util_codes wiki!

Plotly 간단 사용법
===============

    import plotly as pt
    import plotly.graph_objs as go
    import ipywidgets as widgets
    import numpy as np
    from scipy import special

    pt.offline.init_notebook_mode(connected=True)

    x = np.linspace(0, np.pi, 1000)

### matplotlib에서 axis 설정과 비슷
    layout = go.Layout(
        title = "M_values",
        yaxis = dict(
            title='M'
        ),
        xaxis=dict(
            title='micro_seconds'
        )
    )

### 데이터 및 line shape을 정하는 것
    trace1 = go.Scatter(
        x=time_data,
        y=exp_data
        mode='markers+lines',
        name='sin(x)'
        line=dict(
            shape='spline'
        )
    )
    fig=go.Figure(data=[trace1])
    pt.offline.iplot(fig)