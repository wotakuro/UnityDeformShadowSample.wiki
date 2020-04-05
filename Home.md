Welcome to the UnityDeformShadowSample wiki!

Memo 

======= ObjectToWolrdのMatrixはSkinnedMeshRendererの場合かきになる

        SkinnedMeshRenderer skinnedMeshRenderer = targetRenderer as SkinnedMeshRenderer;
        if(skinnedMeshRenderer != null && skinnedMeshRenderer.rootBone != null)
        {
            propertyBlock.SetMatrix("_ObjMat", skinnedMeshRenderer.rootBone.localToWorldMatrix);
        }
        else
        {
            propertyBlock.SetMatrix("_ObjMat", targetRenderer.localToWorldMatrix);
        }