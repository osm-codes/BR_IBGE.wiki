
<table><tr><td> Function / Description / Example </td></tr><tr>
<td>
  <b><code>draw_cell(</code></b><i>integer, integer, integer, boolean, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">Draws a square-cell centered on the requested point, with requested radius (half side) and optional translation and SRID.</
p>  
</td>
</tr><tr>
<td>
  <b><code>draw_cell(</code></b><i>text, boolean, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>draw_cell(</code></b><i>bigint, boolean, integer</i><b><code>)</code> → </b> <i>geometry</i>
    <p class="pgdoc_comment">Wrap to draw_cell(int,int,*) using gid (embedding XY key) instead coordinates.</p>  
</td>
</tr><tr>
<td>
  <b><code>draw_cell_center(</code></b><i>text, boolean, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>draw_cell_center(</code></b><i>bigint, boolean, integer</i><b><code>)</code> → </b> <i>geometry</i>
</td>
</tr><tr>
<td>
  <b><code>geouri_to_geohash(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>geouri_to_gid(</code></b><i>text, integer</i><b><code>)</code> → </b> <i>int8</i>
</td>
</tr><tr>
<td>
  <b><code>gid_contains(</code></b><i>bigint, bigint</i><b><code>)</code> → </b> <i>bool</i>
</td>
</tr><tr>
<td>
  <b><code>gid_to_gid(</code></b><i>bigint, integer</i><b><code>)</code> → </b> <i>int8</i>
</td>
</tr><tr>
<td>
  <b><code>gid_to_level(</code></b><i>bigint</i><b><code>)</code> → </b> <i>int4</i>
</td>
</tr><tr>
<td>
  <b><code>gid_to_name(</code></b><i>bigint</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Converts Bigint gid into original IBGE cell-name.</p>  
</td>
</tr><tr>
<td>
  <b><code>gid_to_quadrante(</code></b><i>bigint</i><b><code>)</code> → </b> <i>int4</i>
</td>
</tr><tr>
<td>
  <b><code>gid_to_quadrante_text(</code></b><i>bigint, text</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>gid_to_xylcenter(</code></b><i>bigint</i><b><code>)</code> → </b> <i>_int4</i>
    <p class="pgdoc_comment">Converts Bigint gid into center-XY Albers, and Level of the cell.</p>  
</td>
</tr><tr>
<td>
  <b><code>gid_to_xylref(</code></b><i>bigint</i><b><code>)</code> → </b> <i>_int4</i>
    <p class="pgdoc_comment">Converts Bigint gid into reference-point XY Albers, and Level of the cell.</p>  
</td>
</tr><tr>
<td>
  <b><code>ijs_to_xysref(</code></b><i>integer, integer, integer</i><b><code>)</code> → </b> <i>_int4</i>
</td>
</tr><tr>
<td>
  <b><code>ijs_to_xysref(</code></b><i>ARRAY</i><b><code>)</code> → </b> <i>_int4</i>
</td>
</tr><tr>
<td>
  <b><code>latlonany_to_gid(</code></b><i>real, real, integer</i><b><code>)</code> → </b> <i>int8</i>
</td>
</tr><tr>
<td>
  <b><code>latlonany_to_gid(</code></b><i>ARRAY, integer</i><b><code>)</code> → </b> <i>int8</i>
</td>
</tr><tr>
<td>
  <b><code>level_to_prefix(</code></b><i>integer</i><b><code>)</code> → </b> <i>text</i>
    <p class="pgdoc_comment">Converts level number (IBGEs grid hierarchical level) to original prefix used in id_unico.</p>  
</td>
</tr><tr>
<td>
  <b><code>level_to_size(</code></b><i>integer</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">Converts level number convention (IBGEs grid hierarchical level) into size of the cell side, in meters.</p>  
</td>
</tr><tr>
<td>
  <b><code>name_to_gid(</code></b><i>text</i><b><code>)</code> → </b> <i>int8</i>
    <p class="pgdoc_comment">Converts IBGE original cell-name string into Bigint gid.</p>  
</td>
</tr><tr>
<td>
  <b><code>name_to_parts(</code></b><i>text</i><b><code>)</code> → </b> <i>_text</i>
    <p class="pgdoc_comment">Splits IBGE cell name string into its 3 parts.</p>  
</td>
</tr><tr>
<td>
  <b><code>name_to_parts_normalized(</code></b><i>text</i><b><code>)</code> → </b> <i>_int4</i>
</td>
</tr><tr>
<td>
  <b><code>name_to_xylcenter(</code></b><i>text</i><b><code>)</code> → </b> <i>_int4</i>
</td>
</tr><tr>
<td>
  <b><code>original_ibge_rebuild(</code></b><i>bigint, bigint, bigint, text, text, text, text, text, text, text, text, integer, integer, integer, intege
r, USER-DEFINED</i><b><code>)</code> → </b> <i>record</i>
    <p class="pgdoc_comment">Original IBGE structure and content. A function like a parametrized VIEW, to void VIEW in QGIS and other scanners.</p>  
</td>
</tr><tr>
<td>
  <b><code>prefix_to_level(</code></b><i>text</i><b><code>)</code> → </b> <i>int4</i>
    <p class="pgdoc_comment">Converts original prefix (used in id_unico) into level number (IBGEs grid hierarchical level).</p>  
</td>
</tr><tr>
<td>
  <b><code>ptgeomany_to_gid(</code></b><i>USER-DEFINED, integer</i><b><code>)</code> → </b> <i>int8</i>
</td>
</tr><tr>
<td>
  <b><code>quadrante_to_gid(</code></b><i>integer</i><b><code>)</code> → </b> <i>int8</i>
</td>
</tr><tr>
<td>
  <b><code>quadrantes(</code></b><b><code>)</code> → </b> <i>_int4</i>
    <p class="pgdoc_comment">List of official quadrants.</p>  
</td>
</tr><tr>
<td>
  <b><code>quadrantes_text(</code></b><i>text</i><b><code>)</code> → </b> <i>_text</i>
</td>
</tr><tr>
<td>
  <b><code>size_to_level(</code></b><i>integer</i><b><code>)</code> → </b> <i>int4</i>
</td>
</tr><tr>
<td>
  <b><code>uncertain_to_size(</code></b><i>integer</i><b><code>)</code> → </b> <i>int4</i>
</td>
</tr><tr>
<td>
  <b><code>xy_to_quadrante(</code></b><i>integer, integer</i><b><code>)</code> → </b> <i>int4</i>
</td>
</tr><tr>
<td>
  <b><code>xy_to_quadrante(</code></b><i>ARRAY</i><b><code>)</code> → </b> <i>int4</i>
</td>
</tr><tr>
<td>
  <b><code>xy_to_quadrante_text(</code></b><i>integer, integer, text</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>xy_to_quadrante_text(</code></b><i>ARRAY, text</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>xy_to_quadrante_valid(</code></b><i>integer, integer</i><b><code>)</code> → </b> <i>int4</i>
</td>
</tr><tr>
<td>
  <b><code>xyl_collapseto_ijs(</code></b><i>integer, integer, integer</i><b><code>)</code> → </b> <i>_int4</i>
</td>
</tr><tr>
<td>
  <b><code>xyl_collapseto_ijs(</code></b><i>ARRAY</i><b><code>)</code> → </b> <i>_int4</i>
</td>
</tr><tr>
<td>
  <b><code>xyl_to_xylcenter(</code></b><i>integer, integer, integer</i><b><code>)</code> → </b> <i>_int4</i>
</td>
</tr><tr>
<td>
  <b><code>xyl_to_xysref(</code></b><i>ARRAY</i><b><code>)</code> → </b> <i>_int4</i>
</td>
</tr><tr>
<td>
  <b><code>xyl_to_xysref(</code></b><i>integer, integer, integer</i><b><code>)</code> → </b> <i>_int4</i>
</td>
</tr><tr>
<td>
  <b><code>xylany_to_gid(</code></b><i>integer, integer, integer</i><b><code>)</code> → </b> <i>int8</i>
</td>
</tr><tr>
<td>
  <b><code>xylany_to_name(</code></b><i>integer, integer, integer</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>xylany_to_name(</code></b><i>ARRAY, integer</i><b><code>)</code> → </b> <i>text</i>
</td>
</tr><tr>
<td>
  <b><code>xylcenter_to_gid(</code></b><i>integer, integer, integer</i><b><code>)</code> → </b> <i>int8</i>
</td>
</tr><tr>
<td>
  <b><code>xylcenter_to_xylref(</code></b><i>integer, integer, integer</i><b><code>)</code> → </b> <i>_int4</i>
</td>
</tr><tr>
<td>
  <b><code>xylref_to_gid(</code></b><i>integer, integer, integer</i><b><code>)</code> → </b> <i>int8</i>
</td>
</tr><tr>
<td>
  <b><code>xylref_to_gid(</code></b><i>ARRAY</i><b><code>)</code> → </b> <i>int8</i>
</td>
</tr><tr>
<td>
  <b><code>xys_collapseto_ijs(</code></b><i>integer, integer, integer</i><b><code>)</code> → </b> <i>_int4</i>
</td>
</tr><tr>
<td>
  <b><code>xys_collapseto_ijs(</code></b><i>ARRAY</i><b><code>)</code> → </b> <i>_int4</i>
</td>
</tr><tr>
<td>
  <b><code>xysany_to_gid(</code></b><i>integer, integer, integer</i><b><code>)</code> → </b> <i>int8</i>
</td>
</tr></table>
